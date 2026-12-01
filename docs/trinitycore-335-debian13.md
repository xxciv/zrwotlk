# Building TrinityCore 3.3.5 on Debian 13

Core: <https://github.com/TrinityCore/TrinityCore>, branch `3.3.5` (GPL-2.0, Wrath of the Lich King
3.3.5a, client build 12340).

This guide builds the core natively on a fresh Debian 13 (trixie) VM, creates its three databases,
prepares client data and starts the servers. It follows upstream's
[Linux requirements](https://trinitycore.info/install/requirements/linux) and
[Linux core installation](https://trinitycore.info/install/Core-Installation/linux-core-installation)
pages, adapted where Debian 13 differs. The layout follows our
[BFA guide](https://github.com/xxciv/zrbfacore/blob/main/docs/bfa-havencore-debian13.md).

**Where Debian 13 differs from upstream's pages**

| Upstream says | On Debian 13 |
|---|---|
| "Debian 13.x: you will need to use `su`" | Use **`su -`**, not plain `su`. Plain `su` keeps your user's `PATH`, which has no `/usr/sbin`, so `dpkg` stops with `'ldconfig' not found in PATH` and the MySQL repository is never set up (step 2). |
| `apt-get install ... libmysqlclient-dev ... mysql-server` | Debian 13 only packages MariaDB. Both packages exist only after Oracle's MySQL APT repository is installed. If that step failed, apt says `has no installation candidate` and suggests `mariadb-server`. Don't install the MariaDB packages (step 2). |
| `apt-get install ... libboost-all-dev` | Works (Boost 1.83), but pulls in about 1 GB. The core only uses four Boost components, so step 1 installs just those. |
| `apt-get install ... p7zip` | Debian 13 moved to the newer `7zip` package. If apt has no `p7zip`, install `7zip` instead (it gives the same `7z` command). It's only needed to unpack the world database (step 5). |
| CMake 3.24, GCC 11.1 or Clang 11, Boost 1.74, OpenSSL 3, MySQL 8.0.34 | Debian 13 has CMake 3.31.6, GCC 14.2, Clang 19, Boost 1.83, OpenSSL 3.5. MySQL 8.4 LTS comes from Oracle. |
| `git clone ... ~/TrinityCore`, install to `~/server` | Same steps, but kept under one folder: `~/wotlk/source`, `~/wotlk/source/build`, `~/wotlk/server`. |

**What was verified, and how.** Every step was run on our Debian 13 VM between 2026-11-29 and 2026-11-30, against the `3.3.5` branch (commit `e6570eb`, 2026-11-28), ending with a client logging in and playing. Problems we hit on the way are noted where they happen (`su -` in step 1, rerunning the database script in step 5).

## 0. VM sizing

| | Minimum | Comfortable |
|---|---|---|
| CPU | 2 cores | 4 cores or more |
| RAM | 4 GB (2 GB plus 2 GB swap, per upstream) | 8 GB |
| Disk | 30 GB | 50 GB (source + build + databases + extracted client data) |

Upstream's minimum for compiling is 2 GB RAM plus 2 GB swap. Below that, the compiler gets killed
(`c++: internal compiler error: Killed (program cc1plus)` or `ld terminated with signal 9`); build with
fewer jobs (`-j1`) or add swap. The 3.3.5 core is much smaller than BFA, but extracted client data with
movement maps still takes several GB.

## 1. Build tools and libraries

Upstream says not to clone, build or run the server as root. Packages are the exception: install them
as root, then do everything else as your normal user. Debian 13 has no `sudo` unless you installed
it, so become root with **`su -`** (with the dash):

```sh
su -
apt-get update
apt-get install -y git clang cmake make gcc g++ tmux wget gnupg xz-utils 7zip \
  libssl-dev libbz2-dev libreadline-dev libncurses-dev zlib1g-dev \
  libboost-dev libboost-filesystem-dev libboost-program-options-dev \
  libboost-regex-dev libboost-locale-dev
```

The four Boost components are the ones the `3.3.5` branch asks for (`dep/boost/CMakeLists.txt`).
`libboost-all-dev` from upstream's list works too. `libmysqlclient-dev` and `mysql-server` come in
step 2, after the MySQL repository is set up.

Upstream recommends Clang and makes it the default compiler:

```sh
update-alternatives --install /usr/bin/cc cc /usr/bin/clang 100
update-alternatives --install /usr/bin/c++ c++ /usr/bin/clang++ 100
```

Upstream's page points `c++` at `/usr/bin/clang`. That works because Clang switches to C++ when called
as `c++`, but `clang++` is the C++ driver, so this guide uses it. Debian's `clang` package (Clang 19)
creates both names. GCC 14 builds the core as well; skip the two lines to keep it.

## 2. MySQL 8.4 LTS (not MariaDB)

Upstream requires MySQL 8.0.34 or newer. Debian 13 only packages MariaDB, so install MySQL 8.4 LTS
from Oracle's APT repository. The core's CMake also accepts MariaDB 10.6.3 or newer (Debian 13 has
11.8), but upstream documents and tests MySQL, so this guide uses MySQL.

Still as root (`su -`):

```sh
wget https://dev.mysql.com/get/mysql-apt-config_0.8.36-1_all.deb -O /tmp/mysql-apt-config_all.deb
DEBIAN_FRONTEND=noninteractive dpkg -i /tmp/mysql-apt-config_all.deb
apt-get update
apt-get install -y mysql-server libmysqlclient-dev
```

For the newest `mysql-apt-config` version, check <https://dev.mysql.com/downloads/repo/apt/>.
`apt-get update` should now list a `repo.mysql.com` line. If it doesn't, the `dpkg` step failed;
the usual reason is a root shell from plain `su` (see the table above). `exit` it, run `su -`, and
run the block again. Without `DEBIAN_FRONTEND=noninteractive`, `dpkg` asks which MySQL series to use;
choose **mysql-8.4-lts**. The `mysql-server` install asks for a MySQL root password; remember it.

Upstream asks for both the InnoDB and MyISAM engines enabled, which they are by default. Server
settings for big imports, with the same values as our BFA server:

```sh
tee /etc/mysql/mysql.conf.d/trinity.cnf <<'EOF'
[mysqld]
max_allowed_packet   = 1G
wait_timeout         = 28800
character-set-server = utf8mb4
collation-server     = utf8mb4_unicode_ci
EOF
systemctl restart mysql
exit   # back to your normal user
```

### Optional: MySQL access from another PC

To manage the databases from a desktop client (HeidiSQL, DBeaver, MySQL Workbench), let MySQL listen on
the LAN and add an account for that PC's address only (`192.168.4.127` here). As root:

```sh
echo "bind-address = 0.0.0.0" >> /etc/mysql/mysql.conf.d/trinity.cnf
systemctl restart mysql
ss -ltnp | grep 3306    # 0.0.0.0:3306, not 127.0.0.1:3306
```

Then, after step 5 has created the databases, a `trinity` account for that PC with rights on the three
server databases only (safer than root, and separate from `trinity@localhost`, which the servers use):

```sh
mysql -u root -p -e "CREATE USER 'trinity'@'192.168.4.127' IDENTIFIED BY 'a-strong-password';
  GRANT ALL PRIVILEGES ON auth.* TO 'trinity'@'192.168.4.127';
  GRANT ALL PRIVILEGES ON characters.* TO 'trinity'@'192.168.4.127';
  GRANT ALL PRIVILEGES ON world.* TO 'trinity'@'192.168.4.127';"
```

For full root access instead, create `'root'@'192.168.4.127'` the same way with
`GRANT ALL PRIVILEGES ON *.* ... WITH GRANT OPTION`. Avoid `'root'@'%'`. If the VM has a firewall, open
TCP 3306 for that address only. If the PC's address changes, create the account again for the new one.

## 3. Source

As your normal user, not root:

```sh
mkdir -p ~/wotlk && cd ~/wotlk
git clone -b 3.3.5 https://github.com/TrinityCore/TrinityCore.git source
```

Upstream's page calls it the "3.3.5a branch" and marks it as recommended for starters; the branch
itself is named `3.3.5`. `master` is a different client (retail) and isn't used here.

### Our patches

Our own features, ported from the [BFA build](https://github.com/xxciv/zrbfacore), live in this repository
under `tools/wotlk`. Apply them to the source before compiling, in this order:

```sh
cd ~/wotlk
git clone https://github.com/xxciv/zrwotlk.git tools-repo
cd source
git apply ../tools-repo/tools/wotlk/dungeon-scale.patch
git apply ../tools-repo/tools/wotlk/personal-xp-rate.patch
git apply ../tools-repo/tools/wotlk/solo-lfg.patch
```

`dungeon-scale.patch` scales 5-man dungeon creatures to the number of players inside, so one player can
clear a dungeon meant for five: health and damage drop to about a third solo and rise in a straight
line to stock values at a full group. No single hit from a scaled creature takes more than 35% of your
max health. Kill XP inside a scaled dungeon stops once you have its completion achievement (quests still
give XP). It is zrbfacore's DungeonScale (`dungeon-scale.patch` with its `-xp`, `-quest-xp` and
`-guardians` follow-ups) in one patch. Files: `scripts/Custom/dungeon_scale.cpp` (new), small core hooks
in `ScriptMgr.h/.cpp`, `Creature.cpp`, `Unit.cpp` and `Player.cpp`, and a `DUNGEON SCALE` block at the
end of `worldserver.conf.dist`. Settings and GM commands: step 7.

`personal-xp-rate.patch` (after `dungeon-scale.patch`) lets each character slow its own leveling:
`.zrxp rate 0.5` halves all XP (kills, quests, exploration), `.zrxp rate 0` stops it, `.zrxp rate 1` is
normal and `.zrxp rate` shows the current rate. The rate is saved per character in a new
`character_xp_rate` table, which `worldserver` creates itself on its next start (the patch puts the SQL
in `sql/custom/characters`). Files: `scripts/Custom/zr_xp_rate.cpp` (new). Every player can use `.zrxp`
(it needs the same permission as `.commands`). `.dungeonscale` stays GM-only (same as `.npc info`). A
dot command an account may not use is sent as normal chat instead.

`solo-lfg.patch` (after `personal-xp-rate.patch`) lets the dungeon finder send a player who queues alone
(or a group of 2-4) into a dungeon right away, as its own group, instead of waiting for a full group of five.
Stock 3.3.5 has no such option. The switch is `DungeonFinder.Solo` (step 7). Random-dungeon rewards still
come from the final boss, and leaving the dungeon alone ends the one-player group as usual. Files:
`LFGQueue.cpp`, `World.h/.cpp` and `worldserver.conf.dist`.

**Already built without them?** Apply the patches in `~/wotlk/source`, then run step 4 again (cmake
picks up the new files) and add the settings from step 7. **Already applied an older version of a
patch?** Reverse it with the copy you applied (`git apply -R <old patch>`), or start clean with
`git checkout -- . && git clean -fd src/server/scripts/Custom sql/custom` (this drops all local changes in
the source), then apply the current patches. After `git pull` (step 10) the patches are
still applied; if a pull refuses because of them, `git stash`, pull, then `git stash pop`.

## 4. Configure and compile

```sh
cd ~/wotlk/source
mkdir build && cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=$HOME/wotlk/server -DTOOLS=1
make -j"$(nproc)" install
```

Run the compile inside `tmux` so it survives a dropped SSH session. If the machine runs out of memory,
use fewer jobs (`-j2`, or `-j1`).

cmake prints `-- Performing Test boost_filesystem_copy_links_without_NO_SCOPED_ENUM - Failed`. Upstream
says that is expected and can be ignored.

Options used here, from upstream's parameter table:

| Option | Meaning |
|---|---|
| `-DCMAKE_INSTALL_PREFIX=$HOME/wotlk/server` | where `make install` puts `bin/` and `etc/` |
| `-DTOOLS=1` | also build the client-data extractors (`mapextractor`, `vmap4extractor`, `vmap4assembler`, `mmaps_generator`). Default is 1; set 0 if you extract on another machine with its own build. |
| `-DSCRIPTS=static` | the default: all scripts built into `worldserver` |
| `-DWITH_WARNINGS=1` | optional: show all compiler warnings |
| `-DCMAKE_BUILD_TYPE=RelWithDebInfo` | optional: keep debug information for crash backtraces. `Debug` for a debug build. |

Afterwards `~/wotlk/server/bin` holds `authserver`, `worldserver` and the extractors, and
`~/wotlk/server/etc` holds `authserver.conf.dist` and `worldserver.conf.dist`.

## 5. Databases

The 3.3.5 core uses three databases: `auth`, `characters` and `world`. Upstream's script creates them
and a `trinity` user, with the password `trinity`. Change it before running the script:

```sh
cd ~/wotlk/source
sed "s/IDENTIFIED BY 'trinity'/IDENTIFIED BY 'choose-a-password'/" sql/create/create_mysql.sql \
  | mysql -u root -p
```

Use a password without a single quote (`'`), which would break the `sed` line.

**Running it again.** If the user or databases already exist (from an earlier attempt), the script stops
with `ERROR 1396 (HY000) at line 1: Operation CREATE USER failed for 'trinity'@'localhost'`. Upstream's
drop script removes the `trinity` user and the `auth`, `characters` and `world` databases; then run the
create line again. Only do this while the databases are still empty (before step 7), since it deletes them:

```sh
mysql -u root -p < sql/create/drop_mysql_8.sql
```

You don't import anything by hand. `worldserver` fills empty databases itself on first start
(`Updates.AutoSetup = 1`): `auth` and `characters` from `sql/base` in the source, and `world` from
the full TDB dump. The `world` dump isn't in git. Download the release that matches the source, which
for this commit is `TDB_full_world_335.26091_2026_09_09.sql`, from
<https://github.com/TrinityCore/TrinityCore/releases>, and put the `.sql` file in
`~/wotlk/server/bin` (the folder `worldserver` runs from):

```sh
grep DATABASE_FULL_DATABASE ~/wotlk/source/revision_data.h.in.cmake   # the file name it expects
cd ~/wotlk/server/bin
7z x ~/Downloads/TDB_full_world_335.*.7z   # the release ships the dump as .7z
```

## 6. Client data

The server needs `dbc`, `maps`, `Cameras`, `vmaps` and (optionally) `mmaps` extracted from a
**3.3.5a (12340)** client. Copy the client to the VM (or run the extractors from step 4's build on the
machine with the client), then from the client folder (the one with `Wow.exe` and `Data/`):

```sh
cd ~/wow-335a-client
B=~/wotlk/server/bin
"$B"/mapextractor                                    # dbc/ maps/ Cameras/
"$B"/vmap4extractor                                  # Buildings/
mkdir -p vmaps && "$B"/vmap4assembler Buildings vmaps
mkdir -p mmaps && "$B"/mmaps_generator               # takes hours
mkdir -p ~/wotlk/server/data
mv dbc maps Cameras vmaps mmaps ~/wotlk/server/data/
```

`mmaps` are optional, but creatures path badly without them. `Buildings/` is only an intermediate
step for `vmaps` and can be deleted afterwards. Upstream also ships
`contrib/extractor.sh`, which runs the same tools from a menu.

## 7. Configuration and first start

```sh
cd ~/wotlk/server/etc
cp authserver.conf.dist authserver.conf
cp worldserver.conf.dist worldserver.conf
chmod 600 authserver.conf worldserver.conf   # they hold the database password
```

Set these in `worldserver.conf`:

| Setting | Value |
|---|---|
| `DataDir` | `"/home/<you>/wotlk/server/data"` (default `"."`) |
| `LogsDir` | `"/home/<you>/wotlk/server/logs"` (create the folder) |
| `LoginDatabaseInfo`, `WorldDatabaseInfo`, `CharacterDatabaseInfo` | `"127.0.0.1;3306;trinity;choose-a-password;auth"` (and `world`, `characters`) |
| `SourceDirectory` | `"/home/<you>/wotlk/source"`, so the updater finds `sql/` |
| `MySQLExecutable` | `"/usr/bin/mysql"` |

and in `authserver.conf`: `LoginDatabaseInfo`, `LogsDir`, `SourceDirectory` and `MySQLExecutable` the
same way. With `sed`, for example:

```sh
cd ~/wotlk/server/etc && mkdir -p ../logs
P='choose-a-password'
sed -i -e "s|^DataDir *=.*|DataDir = \"$HOME/wotlk/server/data\"|" \
  -e "s|^LogsDir *=.*|LogsDir = \"$HOME/wotlk/server/logs\"|" \
  -e "s|^SourceDirectory *=.*|SourceDirectory = \"$HOME/wotlk/source\"|" \
  -e "s|^MySQLExecutable *=.*|MySQLExecutable = \"/usr/bin/mysql\"|" \
  -e "s|;trinity;trinity;|;trinity;$P;|" worldserver.conf authserver.conf
```

Start `worldserver` once on its own, in `tmux`, and let it set up the databases:

```sh
cd ~/wotlk/server/bin
./worldserver
```

It fills the empty databases, applies everything under `sql/updates` (`Updates.EnableDatabases = 7`:
auth, characters and world), then loads the world and ends with `World initialized`. If it exits
early, read `~/wotlk/server/logs/Server.log`; "File ... is missing" means the TDB dump isn't in
`bin/` (step 5), "Map file ... does not exist" means `DataDir` is wrong or client data is missing
(step 6).

### Solo dungeons (DungeonScale)

`dungeon-scale.patch` (step 3) adds its settings to the end of `worldserver.conf.dist`. Copy the block
into your `worldserver.conf` once (the second time, `grep` finds it and nothing is added):

```sh
grep -q '^DungeonScale.Enable' ~/wotlk/server/etc/worldserver.conf || sed -n '/^# DUNGEON SCALE$/,$p' ~/wotlk/server/etc/worldserver.conf.dist >> ~/wotlk/server/etc/worldserver.conf
```

Then restart `worldserver`. Its log shows `[DungeonScale] Loaded config: ENABLED`. Inside a dungeon,
`.dungeonscale info` shows the multipliers in use and whether kills give XP there, and `.dungeonscale
creature` shows them for the selected creature. Make a dungeon easier or harder with lines like
`DungeonScale.Map.36.Damage = 0.25` (36 is The Deadmines), then `.reload config`. Raids are off
(`DungeonScale.Raid.Enable = 0`).

`DungeonScale.XP.StopAfterCompletion` (on unless set to 0) stops kill XP inside a dungeon once you have
an achievement for completing it that counts there: "The Deadmines" or "Utgarde Keep" in Normal and
Heroic, "Heroic: Utgarde Keep" only in Heroic. `DungeonScale.XP.Enable = 0` stops kill XP inside every
scaled instance, for testing. Quests still give XP either way.

### Solo dungeon finder

`solo-lfg.patch` (step 3) adds `DungeonFinder.Solo` next to `DungeonFinder.OptionsMask` in
`worldserver.conf.dist`. It is off when the setting is missing, so add it to your `worldserver.conf`:

```sh
grep -q '^DungeonFinder.Solo' ~/wotlk/server/etc/worldserver.conf || echo 'DungeonFinder.Solo = 1' >> ~/wotlk/server/etc/worldserver.conf
```

Then restart `worldserver` (or `.reload config`). Queue for a dungeon alone: the "dungeon found" window
pops up within a few seconds; accept it to be teleported in. Set it to 0 for the blizzlike five-player queue.

## 8. Realm address, ports and the first account

The realm list ships with `127.0.0.1`. For clients on other machines, set the VM's LAN address:

```sh
mysql -u root -p -e "UPDATE auth.realmlist SET address = '192.168.x.x', localAddress = '192.168.x.x' WHERE id = 1;"
```

Restart `worldserver` after the change (`server shutdown 1` at its console). Then start both servers,
each in its own `tmux` window:

```sh
cd ~/wotlk/server/bin
./authserver
./worldserver
```

At the `worldserver` console, create an account and make it a GM:

```
account create myname mypassword
account set gmlevel myname 3 -1
```

Open these TCP ports if the VM has a firewall:

| Port | Server | Use |
|---|---|---|
| 3724 | authserver | login and realm list |
| 8085 | worldserver | character select and entering the world |

To keep `worldserver` running after a crash or a `.server restart`, start it from a loop inside `tmux`:

```sh
cd ~/wotlk/server/bin
while true; do ./worldserver; echo "worldserver exited ($?), restarting in 10s (Ctrl-C to stop)"; sleep 10; done
```

## 9. Client

A 3.3.5a (12340) client needs no launcher. Point it at the server in `Data/enUS/realmlist.wtf` (or
the folder for your client's locale):

```
set realmlist 192.168.x.x
```

## 10. Updating

```sh
cd ~/wotlk/source
git pull origin 3.3.5
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=$HOME/wotlk/server -DTOOLS=1
make -j"$(nproc)" install
```

`make install` doesn't overwrite your `.conf` files, only the `.conf.dist` templates. Compare the two
after an update for new settings (upstream ships `contrib/conf_merge` for that). `worldserver` applies
new `sql/updates` files on its next start. A new TDB release is only needed for a fresh database.

## 11. Status

| Step | State |
|---|---|
| 1: packages, Clang as default compiler | verified on the VM 2026-11-29 (Clang 19.1.7, GCC 14.2, CMake 3.31.6, Boost 1.83, OpenSSL 3.5.9). The first try failed with plain `su` (`ldconfig` not found, no `mysql-server`); `su -` fixed it. |
| 2: MySQL 8.4 from Oracle's repository, remote access from a LAN PC | verified on the VM 2026-11-29 |
| 3-4: source, compile, install | verified on the VM 2026-11-29 |
| 5: databases | verified 2026-11-29, after a rerun that hit `ERROR 1396` (user left from an earlier attempt; see the drop-and-recreate note) |
| 6-8: client data, configuration, first start, realm | verified 2026-11-29: the server is up and running |
| 9: login and entering the world | verified 2026-11-30: logged in and played from a client on the LAN |
| 3: `solo-lfg` | 2026-12-01: applies cleanly on its own and after the other two, and `worldserver` builds and links with all three. Confirmed working on the VM 2026-11-30 (queued alone, teleported in). |
| 3: our patches (`dungeon-scale`, `personal-xp-rate`) | 2026-12-01: both apply cleanly to `e6570eb` and to the `3.3.5` branch head of that day, and `worldserver` builds and links with them (Clang 18, RelWithDebInfo). Running on the VM 2026-11-30: confirmed working in-game (`.zrxp` as a normal player). |
