# 禁用服务与远程执行面

适用固件：Tesla INFOZ 2026.26.200.11（x86_64）

## 作用

禁用 17 个后台/日志/直播类服务，并封堵 odin 远程执行面（三个网络脚本的参数改名，原远程命令调用链失效），防止车辆被远程执行命令。

## 改动项

| 函数 / 位置 | 作用 |
|---|---|
| 禁用 17 个后台服务（stub） | 把 17 个后台/日志/直播服务的 `/etc/sv/<服务>/run` 换成 `#!/bin/sh` 桩脚本（echo 提示 + sleep 2147483647），这些服务不再运行，减少后台噪声与数据上传。 |
| 封堵 odin 远程执行面 | `ICE_INFO_EXECUTE-SCRIPT.py` / `ICE_INFO_SV-COMMAND.py` / `CID_EXEC.py` 三个脚本里的 `inputScript.value` / `inputAction.value` / `path.value` 引用被改名，原有远程执行命令的调用链失效，防止车辆被远程执行命令。 |
| 切断 APE 外网（iptables mangle） | 建 `NO_ELON_APE_IN` / `NO_ELON_APE_FWD` 两条链：INPUT 链 DROP 来自 `192.168.90.103` / `192.168.90.105` 的 TCP `8441:8445,8885,8888,19004`；FORWARD 链对这两个 IP 的源/目的全 DROP。阻断「车端 ↔ APE」的 relay 与转发。 |

## 涉及文件与服务

- 文件：`/etc/sv/*/run`（17 个服务，非二进制）；`/opt/odin/odin_bundle/odin_bundle/networks/*.py`（非二进制）；
  iptables mangle 链 `NO_ELON_APE_IN` / `NO_ELON_APE_FWD`（内核态，不落盘）
- 服务：`sv restart <各服务>` / `sv restart odin-engine`
- iptables 规则见 `ape-iptables.txt`（逐条命令，可单独执行或跳过）

## 安装（实车，root）

```bash
export PATH=/bin:/usr/bin:/sbin:/usr/sbin:/usr/local/bin
# 1) 若副本不存在先复制：cp -f <原库> <副本> && chmod 644 <副本>
# 2) 按 patches.txt 逐条执行 dd（每条带 od 校验）
# 3) 挂载：umount /<原路径>; mount --bind <副本> <原路径>;
#          mount -o remount,bind,exec,nosuid,nodev <原路径>
# 4) 重启：`sv restart <各服务>` / `sv restart odin-engine`
#    （可选）按 ape-iptables.txt 第 1~4 节建 mangle 链并挂钩
```

## 涉及的服务（17 个）
```
hermes-teleforce  service-shell  screenshare  hermes-grablogs
hermes-eventlogs  hermes-historylogs  hermes-livestream
hermes-dynamic-triggers  data-upload-manager  canlogs
urgent-canlogs  gtw-logger  drmlognotify  paniclognotify
crashlognotify  shell-history-monitor  bwlogger
```

## 校验（安装后）
```bash
grep -l '#__no_elon_stub__' /etc/sv/*/run | wc -l   # 期望 17
grep -c inputScriptX.value /var/car-menu/odin/ICE_INFO_EXECUTE-SCRIPT.py   # 期望 1
grep -c inputActionX.value /var/car-menu/odin/ICE_INFO_SV-COMMAND.py       # 期望 1
grep -c pathX.value /var/car-menu/odin/CID_EXEC.py                         # 期望 1
iptables -w -t mangle -L NO_ELON_APE_IN -n     # 期望 2 条 DROP
iptables -w -t mangle -L NO_ELON_APE_FWD -n    # 期望 4 条 DROP
```

## 回退
```bash
# 服务：umount /etc/sv/<服务>/run（逐个）并 sv restart <服务>
for s in $SV; do umount /etc/sv/$s/run 2>/dev/null; sv restart $s; done
# odin：umount 三个副本（$L1 $L2 $L3），并 sv restart odin-engine
umount /opt/odin/odin_bundle/odin_bundle/networks/Common/lib/ICE_INFO_EXECUTE-SCRIPT.py
umount /opt/odin/odin_bundle/odin_bundle/networks/Common/lib/ICE_INFO_SV-COMMAND.py
umount /opt/odin/odin_bundle/odin_bundle/networks/Gen3/lib/CID_EXEC.py
sv restart odin-engine
# iptables（ape-iptables.txt 第 6 节）
iptables -w -t mangle -D INPUT -j NO_ELON_APE_IN
iptables -w -t mangle -D FORWARD -j NO_ELON_APE_FWD
iptables -w -t mangle -F NO_ELON_APE_IN
iptables -w -t mangle -F NO_ELON_APE_FWD
iptables -w -t mangle -X NO_ELON_APE_IN
iptables -w -t mangle -X NO_ELON_APE_FWD
```

## 说明

- 只改 `/var/car-menu/*.patch` 副本 + bind，不动 `/usr` 原件；重启/断电后挂载消失。
- iptables 规则不落盘，断电/重启即失效，需重跑（`ape-iptables.txt` 第 1~4 节）。
- 完整逐条命令见 `patches.txt`（每项带原字节 od 校验与 dd 写入）。
- 想保留「车端数据 -> APE 上行」时：跳过 `ape-iptables.txt` 整节，并跳过
  `hermes-teleforce` 的 stub/st restart（它才是向 `192.168.90.103/105:8901/teleforce`
  转发的进程）。
