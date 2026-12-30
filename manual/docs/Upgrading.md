> Applies to DrFTPD 4.0.x.

# Upgrading

## From 3.x to 4.x

You cannot keep the virtual file system or the slave files' metadata: 4.x builds the VFS again when the slaves connect and remerge for the first time. In short, from `UPGRADING.txt`:

- Install 4.x as a fresh installation, see [Installation on Linux](Installation-Linux.md) or [Installation on Windows](Installation-Windows.md). Do not install over the old version.
- **User files** that predate 4.x have to be converted. Userfiles are converted correctly if the password is not encrypted. The repository ships a converter in `tools/upgrade` (`migrate-v3-v4.py`). Its README says:
  - copy the directory contents to `runtime/master/`, and put the converter next to your v3 `userdata` directory;
  - run it first in dry-run mode: `python3 migrate-v3-v4.py` (install missing Python libraries as needed);
  - then in execute mode: `python3 migrate-v3-v4.py -e`. This converts the user files and writes a `groups.properties` file with the groups that do not exist yet;
  - options: `-d/--debug`, `-u/--userdata-dir` (default `userdata`), `-e/--exec`, `-g/--group-output-file` (default `groups.properties`);
  - make the shell scripts executable (`chmod 755 *.sh`), compile the Java helper with `./compile.sh` (Linux) or `compile.bat` (Windows), then create the group objects with `./run.sh` (Linux) or `run.bat` (Windows).
  The README of that tool calls the Java part "WIP", so check the result.
- Start the master and add your slaves again ([Adding Slaves](Adding-Slaves.md)). The VFS is built when the slaves merge.
- **Themes and all `.conf` files have to be rebuilt for 4.x.** Copying the old files over gives you a lot of problems.

SSL/TLS also changed in 4.0, see [SSL/TLS](SSL-TLS.md): master-slave connections are always TLS and configured through `slavemanager.ssl.*` and `master.ssl.*`.

## From 4.x to the latest 4.x

`UPGRADING.txt` says to delete the `src` folder of the old source tree before upgrading, then:

```
mvn clean
mvn validate
mvn install
```

(`mvn validate` copies the new default config files into `runtime`, `mvn clean` removes the `lib` and `build` directories there.) Afterwards check that your config files use the new options: compare your `.conf` files with the new `.conf.dist` files.

If DrFTPD runs from another directory than `runtime/master` or `runtime/slave`, stop it and delete all the jars in its `lib` and `build` directories before you copy the new ones, together with the new start scripts. The version is part of the file names: jars that stay from the old version are loaded too, and the old version can then run. Since 4.0.15 the start scripts refuse to start when they find the jars of two versions, and list them.

Remember that a `name.conf` file completely replaces `name.conf.dist`: when a release adds a new key to a `.dist` file, your `.conf` does not get it. Merge new options by hand.

### Command configuration files (4.0.12 and later)

The command definitions in `config/commands/ftp` and `config/commands/irc` now ship as `X.conf.dist`. DrFTPD loads `X.conf` when it exists and falls back to `X.conf.dist` otherwise.

- If you kept `X.conf` files from an earlier version, they now completely replace the new `X.conf.dist` files. Commands added in later releases will not show up until you merge the new `X.conf.dist` into your `X.conf` by hand, or delete your `X.conf` to use the shipped defaults.
- If a command moved from one file to another between versions (for example the request commands moving out of `core.conf`), an old customised `core.conf` together with the new `request.conf.dist` defines the command twice, and the master stops at startup with "already mapped". Remove the duplicate definition from your own `X.conf`.
- If you never customised a command file, delete your `X.conf` so the shipped `X.conf.dist` is used.

The same fallback applies to the main and plugin config files: `config/master.conf`, `config/perms.conf`, `config/plugins/*.conf` and so on.

### Docker

With Docker, `initconfig` copies new defaults with `cp -rn`, which never overwrites existing files. Compare your mounted `config` against `config.dist` in the new image after each upgrade. See [Docker](Docker.md).

### Invalid `master.ip` / `bind.ip` stop the master / slave

A `master.ip` (`master.conf`) or `bind.ip` (`slave.conf`) that is set but cannot be resolved (a typo for example) used to fall back silently to every interface. It now stops the master or the slave at startup, with an error that names the key and the value. Fix the value, or comment the line out to use all interfaces. `master.ip` is read once at startup: a change reloaded with `SITE RELOAD` is logged as needing a restart.

### IMDB: set `omdb.apikey`

IMDB blocks requests from most servers, so the IMDB plugin found nothing on many sites. Set `omdb.apikey` in `config/plugins/imdb.conf` to take the data from OMDb. `SITE IMDB` / `!imdb` needs it. `url.search` is no longer read and can be removed. Votes are now exact, so check the `Votes` conditions of your Autonuke `IMDB` rules. If you use your own themes, add the keys `notfound.nosearch` and `notfound.busy` from `imdb.theme.default` (ftp and irc). See [IMDB and TVMaze](IMDB-and-TVMaze.md).

### Permission checks (4.0.15 and later)

4.0.15 is a security release, upgrade as soon as possible. The configuration does not change, but some commands that worked before can now be refused:

- `SITE RESCAN` only deletes or renames the bad files that the user may delete or rename.
- `RETR` and `STOR` must name the same file as the `PRET` before them, otherwise the answer is 503.
- A group admin can no longer change a siteop or another group admin of the same group.
- `RNTO` and `SITE LINK` refuse names that contain `/`, `\` or `*` (553). For `SITE LINK`, change to the directory first; the target can still be a path.

### Slave day, week and month counters (4.0.15 and later)

The transfer counters of the slaves are reset at the start of each day, week and month. Before, they only grew, so a slave that reached a `monthlytraffic` limit stayed excluded.

### Security fixes in 4.0.16 and 4.0.17

Both are security releases. Go straight to 4.0.17, it has everything of 4.0.16. Upgrade the slaves too, some of the fixes are there. What can be different afterwards:

- Moving a file or directory to another directory (`RNTO`) also needs `upload` (file) or `makedir` (directory) for the new place in `perms.conf`. If a move that should work gets "530 Access denied", add such a line. See [Permissions](Permissions.md).
- A directory can no longer be moved into itself (553).
- `creditloss`, `creditcheck`, `creditlimit`, `nostatsup` and `nostatsdn` match the directory of the file, not the directory the user is in.
- `SITE FIND -delete` takes back credits and upload statistics like `DELE`. Neither takes anything back in a nuked release.
- An IP mask that can't work, such as `x@[.example.com`, is refused. A saved one matches nobody, and the log says "Ignoring the invalid IP mask": remove it with `SITE DELIP <user> <mask>`.
- A deleted or purged user is disconnected at once.
- Dupecheck no longer shows the path of a dupe that `privpath` hides from the user.

### Other changes in 4.0.16 and 4.0.17

- `path.N=/SPEEDTEST` in `speedtest.conf` no longer matches `/SPEEDTEST2`. Give every speedtest directory its own line.
- `LIST` and `MLSD` send names with accents with the bytes the client used. If you set up a client to undo the old double conversion, put it back to its normal setting.

### `SITE REQFILLED` credits the uploaders

The credit for a filled request goes to the users who uploaded it, not to the user who runs the command, and an SFV is only trusted when its uploader also uploaded the release. The new option `reqfilled.credit=runner` in `request.conf` keeps the old behaviour. If you use your own request themes, copy the new keys from the `.default` files (missing keys are taken from them). See [Requests](Requests.md).

### `SITE SPEEDTEST` and slaves behind NAT

`SITE SPEEDTEST` now locates a slave with a private address from the nearest speedtest.net server. If you set `pasv_addr` on a slave only for the speed test, remove it (`SITE SLAVE <name> UNSET pasv_addr`) or set it back to what your clients need. See [Speedtest](Speedtest.md).

See also the `CHANGELOG.txt` and `MAJORCHANGES.txt` in the source tree, and [Building from Source](Building-from-Source.md).
