# Issue
According to my development needs, I need to reconfigure the network configuration every time I start.
The order is

1. Power on.
2. systemd-networkd start
3. update network config, like below, do some changes
```bash
/etc/systemd/network/00-bmc-eth1.network
[Match]
Name=eth1
[Link]
Unmanaged=yes
[Network]
```
4. systemctl reload systemd-networkd

It looks fine after booting for a long time. I manually execution step 3 and 4.  
But I hit an issue in qemu when I make step 3/4 in Start-up process(use a systemd script). 
There is always an error log like below: 
```
[  155.772381] ftgmac100 1e660000.ethernet eth0: NCSI Channel 0 timed out!
[  159.132481] ------------[ cut here ]------------
[  159.133035] WARNING: CPU: 0 PID: 207 at net/sched/sch_generic.c:477 dev_watchdog+0x2a8/0x2c4
[  159.133543] NETDEV WATCHDOG: eth0 (ftgmac100): transmit queue 0 timed out
[  159.134143] CPU: 0 PID: 207 Comm: dropbearkey Not tainted 5.15.34-0626498-dirty-006ed35 #1
[  159.134748] Hardware name: Generic DT based system
[  159.135241] Backtrace:
[  159.135637] [<807fbe0c>] (dump_backtrace) from [<807fc004>] (show_stack+0x20/0x24)
[  159.136240]  r7:00000009 r6:000001dd r5:806b0850 r4:80a06be8
[  159.136587] [<807fbfe4>] (show_stack) from [<808063e4>] (dump_stack+0x28/0x30)
[  159.136983] [<808063bc>] (dump_stack) from [<80115fe4>] (__warn+0xe4/0x150)
[  159.137359]  r5:806b0850 r4:80a75280
```
Before this error log I reload systemd-networkd, will cause network device start fail. But this error don't appear on physical machines.
Thus , I add a dirty delay `sleep 20`, reload  after timeout. It will be fine.

Network start fail log:

```
Jan 01 00:02:02 g220a systemd-networkd[360]: bond1: Gained carrier
Jan 01 00:02:04 g220a systemd-networkd[360]: bond1: DHCPv4 address 10.0.2.15/24, gateway 10.0.2.2 acquired from 10.0.2.2
Jan 01 00:02:04 g220a systemd-networkd[360]: bond1: Gained IPv6LL
Apr 28 10:24:11 g220a systemd-networkd[360]: eth1: Reconfiguring with /etc/systemd/network/00-bmc-eth1.network.
Apr 28 10:24:11 g220a systemd-networkd[360]: eth0: Reconfiguring with /etc/systemd/network/00-bmc-eth0.network.
Apr 28 10:24:13 g220a systemd-networkd[360]: eth1: Link DOWN
Apr 28 10:24:13 g220a systemd-networkd[360]: eth1: Lost carrier
Apr 28 10:24:13 g220a systemd-networkd[360]: eth0: Link DOWN
Apr 28 10:24:13 g220a systemd-networkd[360]: eth0: Lost carrier
Apr 28 10:24:38 g220a systemd-networkd[360]: eth1: Failed to sync link information: Connection timed out
Apr 28 10:24:38 g220a systemd-networkd[360]: eth1: Failed
Apr 28 10:24:39 g220a systemd-networkd[360]: eth0: Failed to sync link information: Connection timed out
Apr 28 10:24:39 g220a systemd-networkd[360]: eth0: Failed
```

# Workaround

That could be the issue. QEMU doesn't really model NCSI. There is
only a simple responder in slirp.
Also at startup, OpenBMC does a few things that could load the CPU
which would slow down very much the overall machine.

with C's suggestion, Use NIC type `bridge` to replace `user`, it can solve this problem temporarily, but need `root` privileges.

My previous qemu command line
```
qemu-system-arm -M g220a-bmc -nographic -drive file=image-bmc,format=raw,if=mtd -net nic,model=ftgmac100,netdev=netdev1 -netdev user,id=netdev1,hostfwd=udp::5623-:623, -net nic,model=ftgmac100,netdev=netdev2 -netdev user,id=netdev2,hostfwd=:127.0.0.1:4222-:22,hostfwd=:127.0.0.1:3443-:443,hostfwd=udp::3623-:623
```

Current command line, No problem. Just need `root` privileges.
```
qemu-system-arm -M g220a-bmc -nographic -drive file=image-bmc,format=raw,if=mtd -net nic,netdev=net0, -netdev bridge,id=net0,helper=./qemu/build/install/libexec/qemu-bridge-helper,br=virbr0, -net nic,netdev=net1, -netdev bridge,id=net1,helper=./qemu/build/install/libexec/qemu-bridge-helper,br=virbr0
```



