> Applies to DrFTPD 4.0.x.

# Requests

The request plugin gives users a way to ask for releases and to mark a request as filled. Requests are kept as directories in a request directory (by default `/REQUESTS`). The directory name shows who asked for what, and filling a request renames the directory.

Example of what you see in the request directory:

```
REQUEST-by.alice-Some.Release.Name-GRP
FILLED-for.bob-Another.Release.Name-GRP
```

## How it works

- `SITE REQUEST <name>` creates the directory `REQUEST-by.<user>-<name>` in the request directory and records the request (who, what, when). It counts against the weekly allowance of the user.
- Somebody uploads the release into that directory.
- `SITE REQFILLED <name>` renames the directory to `FILLED-for.<requester>-<name>`. It is announced on IRC, and the users who uploaded the request are counted in their request statistics (`+1 REQUESTSFILLED`); see [Filling a request](#filling-a-request).
- `SITE REQDEL <name>` deletes the request and its directory. Users can delete their own requests. Deleting the requests of others needs the `request.deleteOthers` permission (siteop by default).
- `SITE REQUESTS` lists the open requests.

The request name is one word (no spaces): `SITE REQUEST Some.Release.Name-GRP`. A name is refused if it is not a legal file name or if it matches one of the `request.deny.N` patterns. A request name that already exists is refused.

When a user is deleted (`SITE DELUSER`), the requests of that user are deleted with the directories. When a user is renamed (`SITE RENUSER`), the request directories of that user are renamed to match.

## Configuration

`config/plugins/request.conf` (copy `request.conf.dist` to `request.conf`). The values are the defaults of the dist file. Changes are read on `SITE RELOAD`.

| Key | Default | Meaning |
|-----|---------|---------|
| `request.dirpath` | `/REQUESTS` | The request directory. |
| `request.createpath` | `true` | Create `request.dirpath` when the master starts, if it does not exist. |
| `request.weekmax` | `2` | Maximum number of requests per user and week. `0` means unlimited. A user who has reached it gets "Access denied - You have reached max(N) number of requests per week". The count is reset to zero for all users at the weekly reset. |
| `request.weekexempt` | empty | Users who are not limited by `request.weekmax`. Permission syntax as in [Permissions](Permissions.md), for example `=siteop`. |
| `request.weekdecrease` | `false` | Give the allowance back when a request is deleted with `SITE REQDEL`. |
| `request.deny.1` | `[^\\p{ASCII}]` | A regular expression. A request name is refused if the expression is found in it. The default refuses any non-ASCII character. Add `request.deny.2`, `request.deny.3`, ... for more patterns (numbered without gaps). |
| `reqfilled.credit` | `uploaders` | Who is credited when a request is filled: `uploaders` or `runner`, see [Filling a request](#filling-a-request). Any other value is logged as a warning and `uploaders` is used. |
| `reqfilled.minsize` | `1MiB` | Smallest size the request directory must hold to be filled. Digits with an optional unit (`K`, `M`, `G`, `T` are 1000-based; `KiB`, `MiB`, `GiB`, `TiB` are 1024-based), from 1 byte to 1TiB. Empty files and files still being uploaded do not count. A bad value is logged as a warning and the default is used. |
| `reqfilled.prefix` | `FILLED-for.` | Prefix of the directory name of a filled request. |
| `request.prefix` | `REQUEST-by.` | Prefix of the directory name of an open request. |
| `request.dateformat` | `yyyy-MM-dd @ HH:mm` | Date format used in the `SITE REQUESTS` listing. |

### Filling a request

With `reqfilled.credit=uploaders` (the default), any user allowed to run `SITE REQFILLED` can fill a request, and the credit goes to the users who uploaded the files, not to the user who runs the command.

- The files that count are not empty, not being uploaded, and are in the request directory or its sub directories. Together they must add up to `reqfilled.minsize`.
- Each uploader whose own files add up to `reqfilled.minsize` gets `+1 REQUESTSFILLED`. Users that no longer exist get nothing. If no uploader qualifies, the fill is refused. The reply lists the credited users.
- If the [Zipscript](Zipscript.md) plugin is installed and the release has `.sfv` files, only files listed in an SFV with a matching CRC count, and every SFV must be complete. The fill is refused when an SFV is incomplete (the reply names the directory), when an `.sfv` is still being uploaded by the user who uploaded most of the files (see below), or when an SFV cannot be read yet (try again later). One SFV is read per directory, the first finished `.sfv`.
- An SFV is only trusted when the owner of the `.sfv` file uploaded more than half of the bytes of the files it lists that are there, and more than half of the bytes of the files of its directory. An SFV that is not trusted is ignored, as if the directory had no `.sfv`: it does not block the fill and does not narrow the files that count. An SFV whose `.sfv` owner is not known (no owner, or `drftpd`, the owner given to files found on a slave at remerge) is never trusted, so do not create a user named `drftpd`. An `.sfv` that is not finished (still being uploaded, empty or without a transfer time) is decided the same way using the other files of its directory: it is ignored when its owner is not known or did not upload more than half of them, and it still blocks the fill when its owner uploaded most of them or when no other file is there yet. When a directory has more than one unfinished `.sfv` (the zipscript refuses a second `.sfv` only once the first one is finished), each one is decided that way, and one that blocks is enough to refuse the fill. The reply has one line for each ignored SFV, with its directory and the reason. This stops a fake `.sfv` uploaded first from blocking a fill or taking the credit.
- Without an SFV, or without the zipscript plugin, only the sizes are checked.
- Users matching `request.fill.override` (set in the `SITE REQFILLED` command definition) can force a fill: the SFV checks are skipped and nobody has to qualify (then nobody is credited). `reqfilled.minsize` still applies to the total.

With `reqfilled.credit=runner`, the user who runs the command gets the credit and must own at least `reqfilled.minsize` of the files (with `request.fill.override`: of all the files). SFV files are not checked.

### Per command settings

The command files also carry settings (see [Site-Commands](Site-Commands.md)):

- `request.deleteOthers` on `SITE REQUEST` and `SITE REQDEL` is the permission that allows deleting other users' requests. The default is `=siteop`.
- A `request.dirpath` line inside a command definition overrides the request directory for that command, which allows several request directories (for example a separate directory for a second set of commands).

## Commands

| Command (FTP / IRC) | Default permission | Description |
|---------------------|--------------------|-------------|
| `SITE REQUEST <nameofrequest>` / `!request` | `=request =siteop` | Add a request. Needs the `request` group or siteop. |
| `SITE REQFILLED <nameofrequest>` / `!reqfilled` | `*` | Mark a request as filled. |
| `SITE REQDEL <nameofrequest>` / `!reqdel` | `=request =siteop` | Delete a request. |
| `SITE REQUESTS` / `!requests` | `*` | List the open requests. |
| `SITE FIXREQUESTS` / `!fixrequests` | `=siteop` | Repair the request directory so that it matches the stored requests: missing directories are created again, requests of users that no longer exist are removed, and unexpected empty directories are deleted. Unexpected directories that are not empty are only reported. |

The default permissions mean that a user has to be in a group named `request` to ask for requests. Create that group and add users, or change the `perms` line (for example to `*`). See [Users-and-Groups](Users-and-Groups.md) and [Site-Commands](Site-Commands.md). On IRC the commands are defined in `config/commands/irc/request.conf` / `request.conf.dist` (see [IRC-Commands](IRC-Commands.md)); they accept input from anywhere and answer where they were asked.

Example `SITE REQUESTS` output with the default theme:

```
REQUESTS:
[1] Some.Release.Name-GRP by alice on 2026-01-15 @ 10:30
Use SITE REQFILLED <name> after you fill a request.
```

## IRC announces

Announce types: `request`, `reqfilled`, `reqdel`. They have no path, so each has a single destination in `irc.announce.conf`, with a fallback to `default.destination` (see [Sitebot](Sitebot.md)):

```
request.destination=public
reqfilled.destination=public
reqdel.destination=public
```

The text is in `config/themes/irc/request.announcer.theme`:

```
request=${color}15${bold}REQUEST${bold}${coloroff}: ${bold}${requestname}${bold} by ${bold}${owner}${bold}${color}14${bold}/${bold}${coloroff}${ownerGroup}.
reqfilled=${color}15${bold}FILLED${bold}${coloroff}: ${bold}${issuer}${bold}${color}14${bold}/${bold}${coloroff}${issuerGroup} filled ${bold}${requestname}${bold} created by ${bold}${owner}${bold}${color}14${bold}/${bold}${coloroff}${ownerGroup}.
reqdel=${color}15${bold}REQDEL${bold}${coloroff}: ${bold}${issuer}${bold}${color}14${bold}/${bold}${coloroff}${issuerGroup} deleted ${bold}${requestname}${bold} created by ${bold}${owner}${bold}${color}14${bold}/${bold}${coloroff}${ownerGroup}.
```

Tags: `requestname`, `requestroot` (path of the request directory), `owner`, `ownerGroup` (who made the request), `issuer`, `issuerGroup` (who ran the command).

## Themes

| File | Covers |
|------|--------|
| `config/themes/ftp/request.theme` | Replies of the request commands over FTP. |
| `config/themes/irc/request.theme` | Replies of the request commands on IRC. |
| `config/themes/irc/request.announcer.theme` | The announces above. |

Keys in `request.theme` include `request.success`, `request.exists`, `request.error`, `reqfilled.success`, `reqfilled.error`, `reqfilled.exists`, `reqfilled.notfound`, `reqfilled.root.notfound`, `requests.header`, `requests.list`, `requests.footer`, `reqdel.success`, `reqdel.notfound`, `reqdel.notowner`, `reqdel.root.notfound` and `reqdel.error`. The tags are `request.name`, `request.root`, `request.user`, `request.date`, `num` and `user`. See [Themes](Themes.md) for how to change them.

## Related pages

- [Sitebot](Sitebot.md), [Permissions](Permissions.md), [Users-and-Groups](Users-and-Groups.md), [Themes](Themes.md)
- The default `sfvfirst.pathignore` of the [Zipscript](Zipscript.md) already skips `/REQUESTS/*`.
