# BuyVM IPv6 /48: Do You Get the Whole Block, and How Do You Make Every Address Work? (Stallion Setup, netplan Routes, and the sysctl Most Guides Skip)

Every BuyVM KVM slice ships with a routed /48 IPv6 subnet, and none of it works the moment the VPS boots. Four things have to happen first: assign a primary IPv6 in Stallion, point the /48's nexthop at that address, add a `type: local` route for the block in netplan, and enable `net.ipv6.ip_nonlocal_bind`. With all four in place, any address in the block can open an outbound connection, and you stop filing panel requests to add IPs one at a time.

> **Who this is for:** anyone who needs many independent IPv6 addresses on one box (mail, per-customer services, crawlers) or wants to serve reverse DNS for the block from their own nameservers.
> **Time:** roughly 15 minutes, one netplan change, no reboot.
> **Prerequisite:** you can edit YAML over SSH and you know where Stallion's console lives in case the network config goes sideways.

👉 [See current BuyVM KVM plans and prices](https://my.frantech.ca/aff.php?aff=7343)

## What the /48 actually is

A /48 contains 65,536 /64 networks, or 2^80 individual addresses. BuyVM hands one to every VPS, and it is a *routed* subnet, meaning it is not the address your machine uses to reach the internet. That default address is a separate "primary" IPv6 you assign in the panel, and the routed block is delivered to your VPS through it. Keep those two objects apart and the rest of the setup is mechanical.

The same panel area also lets you delegate reverse DNS for the block to two nameservers you control. That matters if you plan to send mail from addresses inside the /48, because IPv6 reverse zones are delegated per prefix and you cannot fix rDNS record by record through a support ticket.

## BuyVM plans and current prices

The IPv6 allocation does not scale with the plan: the 512 MB slice gets the same /48 as the 32 GB one. BuyVM announced its first price increase in October 2026, so the figures below are the new-order prices from that notice, not the older numbers still quoted in reviews from previous years.

| Plan | RAM | Storage / CPU | Price (monthly, new orders) | Order |
| --- | --- | --- | --- | --- |
| KVM Slice 512 | 512 MB | 10 GB SSD | $3 | [KVM Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1024 | 1 GB | 20 GB SSD | $5 | [KVM Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2048 | 2 GB | 40 GB SSD | $10 | [KVM Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 4096 | 4 GB | 1 dedicated CPU core | $20 | [KVM Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 8GB | 8 GB | 2 dedicated CPU cores | $38 | [KVM Slice 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 12GB | 12 GB | 3 dedicated CPU cores | $56 | [KVM Slice 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 16GB | 16 GB | 4 dedicated CPU cores | $75 | [KVM Slice 16GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 20GB | 20 GB | 5 dedicated CPU cores | $95 | [KVM Slice 20GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 24GB | 24 GB | 6 dedicated CPU cores | $115 | [KVM Slice 24GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 28GB | 28 GB | 7 dedicated CPU cores | $130 | [KVM Slice 28GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 32GB | 32 GB | 8 dedicated CPU cores | $145 | [KVM Slice 32GB](https://my.frantech.ca/aff.php?aff=7343) |

Existing customers were moved to lower revised prices at renewal rather than the full new-service figure: $2.50 for the 512, $4.50 for the 1024, $8.50 for the 2048, $17 for the 4096, and so on up the range. If you are already a customer, that is the number that applies to you.

👉 [Check today's price on the KVM Slice order page](https://my.frantech.ca/aff.php?aff=7343)

## Step 1: assign a primary IPv6 in Stallion

Log into Stallion at `manage.buyvm.net` with the same credentials as the Frantech client area, open the VPS, go to **Networking → IPv6**, and click **Assign IPv6 Address**. Fill only the last field with a small number. `1` is easy to remember and produces something like `2605:6400:aaaa:bbbb::1`. Switch it on, then **Save Changes**.

This address is what the VPS will use as its source for outbound IPv6 traffic. It sits in BuyVM's own network block, not in the routed /48 you are about to enable, and it is what the nexthop dropdown on the next screen is looking for.

## Step 2: point the routed /48 at that address

Open **Networking → Routed Subnets**. Your /48 is listed with a gear icon on the right. Click it, then choose the primary address you just created from the **Nexthop IP address** dropdown. Leave **Delegated Nameserver #1** and **#2** empty unless you intend to serve IPv6 reverse DNS yourself. Save, then **Save Changes**. The row should now read `ENABLED`.

Older guides from 2021 skip this screen entirely, because the routed-subnet flow was not documented at the time. If your panel has a Routed Subnets tab, it applies to your VPS.

### The mix-up that breaks most first attempts

Adding an address out of the /48 to netplan and finding nothing responds is the most common failure, and it comes from treating two panel pages as one. The IPv6 page gives you a single address on BuyVM's network. Routed Subnets gives your VPS the entire block and tells BuyVM's router where to send it. You need both, and the nexthop must be the address from the first page, or the route has nowhere to land.

## Step 3: write the netplan config

On Ubuntu 24.04 installed from a BuyVM template, the file is `/etc/netplan/01-netcfg.yaml`. If it is not there, list `/etc/netplan` and edit whatever YAML is present. Confirm the interface name with `ifconfig` before you start: it can be `eth0`, `eth1`, `ens3` or `ens18`. The example below uses `eth0`, a Las Vegas slice, and placeholder prefixes.

yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - '1.2.3.4/24'                    # your IPv4; BuyVM IPv4 sits in a /24
        - '2605:6400:aaaa:bbbb::1/48'     # primary IPv6; /48 suffix required
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
          - 2001:4860:4860::8888
          - 2606:4700:4700::1111
      routes:
        - to: default
          via: '1.2.3.1'                  # IPv4 gateway: last octet of your IP set to 1
        - to: default
          via: '2605:6400:20::1'          # IPv6 gateway, Las Vegas
        - to: '2605:6400:cccc::/48'       # the routed /48 shown in Routed Subnets
          scope: link
          type: local


Three details carry the weight here.

The `/48` suffix goes on **every** IPv6 address you configure, not `/64`. BuyVM allocates addresses out of a /48, and `ifconfig` will show `prefixlen 48` once it is applied. Copy the prefix length the panel uses on your slice instead of assuming the /64 you may be used to from other hosts.

The IPv6 default route needs the gateway for your location. Las Vegas uses `2605:6400:20::1`; Luxembourg uses `2605:6400:30::1`. For other locations, click the gear icon next to any assigned IPv6 in the panel and open **Network Settings**, which shows the gateway for that VPS.

The third route, `to: '…::/48'` with `scope: link` and `type: local`, is what turns the block into a usable pool. It tells the kernel that the whole prefix is local to this interface, so packets for addresses you have not individually configured are accepted rather than dropped.

## Step 4: enable ip_nonlocal_bind, then verify

A local route alone still leaves applications unable to bind to an address that is not configured on the interface. One sysctl closes that gap:

bash
# temporary, lost on reboot
sudo sysctl -w net.ipv6.ip_nonlocal_bind=1

# temporary plus persistent
sudo sysctl -w net.ipv6.ip_nonlocal_bind=1 | sudo tee /etc/sysctl.d/ipv6_ip_nonlocal_bind.conf


Now test with addresses you never wrote into netplan. This is the published output from a May 2025 walkthrough on a Las Vegas slice running Ubuntu 24.04:

bash
curl ipv6.ip.sb --interface 2605:6400:cccc::1
2605:6400:cccc::1

curl ipv6.ip.sb --interface 2605:6400:cccc::1234
2605:6400:cccc::1234

curl ipv6.ip.sb --interface 2605:6400:cccc:a:b:c:d:e
2605:6400:cccc:a:b:c:d:e


Each request leaves from a different address in the block, and none of those addresses appears in the netplan file. That is the entire value of a /48: you add capacity by picking the next address, not by editing YAML and restarting the network stack.

If `curl ipv6.ip.sb` without `--interface` already returned your primary address, IPv6 transit is working and only the pool behaviour was missing.

## Apply it without locking yourself out

Use `sudo netplan try`. It applies the configuration under a rollback timer and asks you to press Enter to keep it. If the gateway is wrong and SSH drops, the timer restores the previous config on its own. `netplan apply`, which the 2021 guide used, has no such safety net: one bad gateway and your only way back in is Stallion's **Web Based Console**, logging in with the same credentials and reverting the file by hand.

Run `sudo chmod 600 /etc/netplan/01-netcfg.yaml` first if you want to silence netplan's permissions warning. A successful session looks like this:


sudo netplan try
Do you want to keep these settings?
Press ENTER before the timeout to accept the new configuration
Changes will revert in 119 seconds
Configuration accepted.


## Only the first /64 responds: what to check

An address inside the /48 appearing on the interface while everything outside the first /64 times out has two possible causes, and they live at opposite ends of the wire.

Start on your own box. Run `ip -6 route` and look for the `local` entry covering your /48. If it is missing, netplan did not take the third route and nothing in the block will work. Then confirm `sysctl net.ipv6.ip_nonlocal_bind` returns `1`. Those two checks cover most cases, including the classic one where the primary address pings fine but any other address in the block refuses to bind.

If both are correct and traffic still dies at the /64 boundary, the problem is upstream. A user on a hosting forum in January 2025 reported exactly this on a BuyVM instance and said it took two tickets to get the full /48 pushed to the hypervisor. Treat that as one customer's account, not as BuyVM policy: BuyVM's own documentation and the 2025 walkthrough both describe the entire block working, and the thread that report came from was started by a customer of a different provider whose support blamed RIPE allocation policy for routing only the first /64. RIPE does not impose that; the provider had simply installed a /64 route. If you hit it, open a ticket asking them to confirm the route for the full /48 toward your VPS, and quote the prefix from the Routed Subnets page.

## FAQ

**Where is my IPv6 gateway?** Las Vegas is `2605:6400:20::1` and Luxembourg is `2605:6400:30::1`. Every other location shows its gateway in the panel: gear icon next to an assigned IPv6, then Network Settings.

**Why /48 on the address instead of /64?** Because BuyVM allocates out of a /48 and both published setup guides keep that suffix on every address. The interface ends up with `prefixlen 48` on each entry.

**Do I have to run my own nameserver?** No. The delegated nameserver fields on the Routed Subnets page can stay empty. Fill them only if you want to answer reverse DNS queries for the block yourself, which is worth the effort if you send mail from many addresses.

**Does the /48 cost extra?** Every KVM slice includes one, and neither BuyVM's documentation nor the published walkthroughs mention an IPv6 surcharge. The October 2026 notice only changes slice prices.

**Can I go IPv6-only?** Yes, once the local route and sysctl are in place. Services can bind to any address in the block and reach IPv6 destinations without touching the panel again.

**How does this compare with providers that put the primary address inside the /48?** Some hosts, Aeza among them, give you a /48 with the primary address and gateway inside the same prefix, which needs an NDP proxy daemon such as ndppd on the VPS. BuyVM's separate routed /48 avoids that extra piece of software.

## Which slice to buy

The /48 is identical across the range, so pick on RAM and CPU alone. A $3 KVM Slice 512 is enough for a mail relay, a handful of IPv6-only services, or testing this setup. The 2048 at $10 covers a small web stack that also wants the address pool. The 4096 at $20 is where a dedicated CPU core starts, and that is the jump worth paying for if the box will run anything latency-sensitive. Buying a bigger slice for a bigger IPv6 block does not work, because there is no bigger block.

Two things to confirm before checkout: the price on the order page, since the October 2026 adjustment is recent, and that you assign the primary IPv6 **before** opening Routed Subnets, because the nexthop dropdown only lists addresses that already exist.

👉 [Get a BuyVM KVM Slice and set up its /48](https://my.frantech.ca/aff.php?aff=7343)
