# Overview

| Variable | Default | Description |
| --- | --- | --- |
| `ZVM_HOME` | `$HOME/.local/share/zvm` | The path where `zvm` stores installed Zig versions |
| `ZVM_BIN` | `$HOME/.local/bin` | The path where `zvm` puts symlinks to the active Zig version |

# Multi-user installation

To install Zig versions for multiple users, you should set `ZVM_HOME` and `ZVM_BIN` to a path that is accessible to all users. For example:
```shell
ZVM_HOME=/usr/local/share/zvm \
ZVM_BIN=/usr/local/bin \
zvm i -u master
```