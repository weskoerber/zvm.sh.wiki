# Overview

| Command | Alias | Description |
| --- | --- | --- |
| `list` | `ls` | List Zig versions |
| `install` | `i` | Install a Zig version |
| `use` | N/A | Use an installed Zig version |
| `uninstall` | `rm` | Remove an installed Zig version |
| `prune` | N/A | Remove all but active Zig version |
| `help` | `h` | Print help |

## list, ls
List Zig versions. By default, lists versions from the remote index.

### Options
| Option | Description |
| --- | --- |
| `-i, --installed` | List Zig versions available in the remote index |

## install, i
Install a new Zig version

### Options
| Option | Description |
| --- | --- |
| `-e, --exact` | Attempt to install  |
| `-s, --src` | Build and install the latest commit on the `master` branch |
| `-u, --use` | Set version active after installing |

## use
Use an installed version

### Options
None.

## uninstall, rm
Remove an installed Zig version

### Options
| Option | Description |
| --- | --- |
| `-l, --use-latest` | Fallback to latest version after uninstalling  |
| `-f, --force` | Forcefully uninstall, even if version is active |

## prune
Uninstalls all but the current version. Useful for cleaning up old versions.

### Options
None.

## help, h
Print usage information.

### Options
None.