## Overview

| Variable | Default | Description |
| --- | --- | --- |
| `ZVM_HOME` | `$HOME/.local/share/zvm` | The path where `zvm` stores installed Zig versions. |
| `ZVM_BIN` | `$HOME/.local/bin` | The path where `zvm` puts symlinks to the active Zig version. |
| `ZVM_MIRROR` | N/A | The mirror `zvm` uses to fetch the index, download tarballs, etc. If not specified, `zvm` will choose a mirror at random from the `ZVM_MIRRORLIST` file. |
| `ZVM_MIRRORLIST` | [Ziglang.org community mirrorlist](https://ziglang.org/download/community-mirrors.txt) | The list of mirrors `zvm` will consider. See the [Mirror list](#mirror-list) section for details. |

## Multi-user installation

To install Zig versions for multiple users, you should set `ZVM_HOME` and `ZVM_BIN` to a path that is accessible to all users. For example:
```shell
ZVM_HOME=/usr/local/share/zvm \
ZVM_BIN=/usr/local/bin \
zvm i -u master
```

## Mirror list

`zvm` uses a a mirror list file that contains available mirrors. By default, this list is sourced from `mirrors.json` in the [Ziglang.org community mirrorlist](https://ziglang.org/download/community-mirrors.txt). See the [Community Mirrors page](https://ziglang.org/download/community-mirrors/) for more info.

The mirror list is fetched via cURL and saved to `$ZVM_HOME/mirrors.txt`. Because this is fetched via cURL, the mirror list can be sourced from a local file. For example, if you want to add an entry to the mirror list, you can download the [`mirrors.txt`](https://ziglang.org/download/community-mirrors.txt) file manually, add the entry, and tell `zvm` to use this file as the mirror list:
```shell
mkdir -p ~/.config/zvm && \
curl -s https://ziglang.org/download/community-mirrors.txt -o ~/.config/zvm/custom_mirrors.txt
echo 'https://mirror.weskoerber.com/zig' >> ~/.config/zvm/custom_mirrors.txt
```
Then, you can tell `zvm` to use this mirror list:
```shell
ZVM_MIRRORLIST=~/.config/zvm/custom_mirrorlist.json zvm ls
```

Alternatively, you can modify the mirror list located in `$ZVM_HOME/mirrors.txt` in-place. However, if you refresh the mirror list with `zvm mirror --refresh` you'll lose your changes as this will overwrite the file.