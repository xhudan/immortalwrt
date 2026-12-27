# Ethernet WAN: taking internet in on lan1 or lan2

By default both ethernet ports are LAN (`br-lan = lan1 lan2`, matching the vendor
firmware) and the WAN is the cellular modem. Either port can instead take the internet
in from an upstream router, so the board routes for its LAN and Wi-Fi like any other
router. This is configuration only: no patch or rebuild is needed.

## Status

Verified on hardware on 2026-12-27, against an upstream router handing out DHCP on a
gigabit port:

| Layout | ImmortalWrt (`r43597+935-867830fab0b`) | NSS variant |
|---|---|---|
| WAN on lan1 (1G), LAN on lan2 (2.5G) | ✅ DHCP lease, board and LAN client online | ✅ |
| WAN on lan2 (1G), LAN on lan1 | ✅ | ✅ |

The checks were: `wan_eth` up with a lease, default route through it, ping and DNS from
the board, an HTTP connectivity check from the board and from a client on the LAN port,
and LuCI reachable from the LAN.

What the two ports do:

- **lan1** is the IPQ5018 internal GE PHY: 10/100/1000 natively.
- **lan2** is the RTL8221B. Its SerDes is pinned at 2500BASE-X (patch `0972`), and it
  rate-matches slower copper speeds internally. It was tested at 2.5G (as LAN) and at 1G
  (as WAN). **100M has not been tested.** If the upstream port is 100M, put it on lan1.

lan2 depends on the RTL8221B driver (`kmod-phy-realtek`). If
`readlink /sys/class/net/lan2/phydev/driver` names `Generic Clause 45 PHY`, the
driver is missing from the image. The link still comes up, but the port receives
nothing: `ethtool -S lan2 | grep mmc_rx_framecount_gb` stays at 0.

## Making lan1 the WAN

Do this from a client on **lan2** or on Wi-Fi. The port you are converting stops serving
the LAN as soon as the change applies.

```sh
# lan1 leaves the LAN bridge
uci set network.@device[0].ports='lan2'      # check the section first: uci show network | grep ports

# the board has no MAC in hardware; give the WAN port a fixed one of its own,
# locally administered, so the upstream DHCP server sees a stable client
uci set network.wandev=device
uci set network.wandev.name='lan1'
uci set network.wandev.macaddr='<a unique locally administered MAC>'

# the WAN interface; metric 10 puts it ahead of the cellular WAN
uci set network.wan_eth=interface
uci set network.wan_eth.proto='dhcp'
uci set network.wan_eth.device='lan1'
uci set network.wan_eth.metric='10'

# put it in the firewall wan zone (masquerade, input REJECT)
uci add_list firewall.@zone[1].network='wan_eth'   # check that zone[1] is 'wan'

uci commit network; uci commit firewall
reboot
```

After the reboot, plug the upstream router into lan1 and the LAN clients into lan2.

## Making lan2 the WAN

Same steps with the ports swapped: `ports='lan1'`, and `lan2` as the `device` of both
`wandev` and `wan_eth`. Do it from a client on **lan1** or on Wi-Fi.

## Switching back to both LAN

```sh
uci delete network.@device[0].ports
uci add_list network.@device[0].ports='lan1'
uci add_list network.@device[0].ports='lan2'
uci delete network.wan_eth
uci delete network.wandev
uci del_list firewall.@zone[1].network='wan_eth'
uci commit network; uci commit firewall
reboot
```

**Unplug the upstream router from the board before this reboot.** If it stays plugged
in, it ends up inside the board's LAN bridge, and the two DHCP servers (the board's and
the router's) then answer the same clients.

## Gotchas

- **Apply with `reboot`.** On the NSS variant, `/etc/init.d/network restart` left lan1
  and Wi-Fi passing no traffic until a power-cycle. It was not tried on ImmortalWrt, so a
  reboot is the tested path on both. A reboot also avoids bouncing the cellular WAN by
  hand.
- **Check the subnet.** If the upstream router also uses `192.168.1.0/24`, move the
  board's LAN first (`uci set network.lan.ipaddr='192.168.2.1/24'`), or the WAN lease
  collides with the LAN.
- **There is no failover.** With the cellular WAN still configured, the lower metric
  only picks the preferred default route. If the ethernet upstream keeps its link but
  loses internet, traffic does not move to cellular. `mwan3` is not the answer here (see
  `README.md`). If ethernet is the only uplink, `uci set network.wan.disabled='1'` turns
  the cellular WAN off.
- **Check which port is which before plugging.** A client on the WAN port gets no lease,
  because the WAN port is a DHCP client and has no server. An upstream router on the
  LAN port joins the board's LAN, as in the switching-back note above.
- **Throughput was not measured.** Without NSS, routing runs on the two A53 cores
  (software flow offloading: `uci set firewall.@defaults[0].flow_offloading='1'`). On the
  NSS variant, ECM does the offload.
