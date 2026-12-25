# 17 服务 stub / odin 远程执行面

适用固件：Tesla INFOZ 2026.26.200.11（x86_64）

## 作用

禁用 17 个后台/日志/直播类服务，并削弱 odin 远程执行面（三个网络脚本参数改名）。

## 改动项

| 函数 / 位置 | 作用 |
|---|---|
| 17 个服务 stub（no-elon） | 把 `/etc/sv/<服务>/run` 换成 `#!/bin/sh` 桩（echo 提示 + sleep 2147483647），减少后台噪声与上传。 |
| odin 三个网络文件 connection 改名 | `ICE_INFO_EXECUTE-SCRIPT.py` / `ICE_INFO_SV-COMMAND.py` / `CID_EXEC.py` 里 `inputScript.value` / `inputAction.value` / `path.value` 改成带 X 后缀，原引用失效。 |

## 涉及文件与服务

- 文件：`/etc/sv/*/run`（非二进制）；`/opt/odin/.../networks/*.py`（非二进制）
- 服务：`sv restart <服务>` / `sv restart odin-engine`

## 安装（实车，root）

```bash
export PATH=/bin:/usr/bin:/sbin:/usr/sbin:/usr/local/bin
# 变量（按需）
# 详见 patches.txt 里的逐条 dd 命令（需要副本存在）
# 1) 若副本不存在先复制：cp -f <原库> <副本> && chmod 644 <副本>
# 2) 按 patches.txt 逐条执行 dd（每条带 od 校验）
# 3) 挂载：umount -l <原路径>; mount --bind <副本> <原路径>;
#          mount -o remount,bind,exec,nosuid,nodev <原路径>
# 4) 重启：`sv restart <服务>` / `sv restart odin-engine`
```

## 回退

```bash
# umount -l <原路径> && 重启服务（恢复原厂）；或用原字节 dd 写回副本
```

## 说明

- 只改 `/var/car-menu/*.patch` 副本 + bind，不动 `/usr` 原件；重启/断电后挂载消失。
- 完整逐条命令见 `patches.txt`（每项带原字节 od 校验与 dd 写入）。
- 该文件由《改动大全-实车执行-2026-12-23.txt》按项目拆出，保持原偏移与字节。
