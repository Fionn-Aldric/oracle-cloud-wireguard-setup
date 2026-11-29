Since you're starting from a clean restore, here's the full setup again, adjusted for your restored server. Nothing in this guide edits `rules.v4` or reloads the firewall, and that's how you got locked out last time.

**Why this setup can't lock you out:**
- WireGuard only ever adds rules that *allow* traffic. It never adds a rule that blocks anything, so it can't cut off SSH.
- You test WireGuard before making it start at boot. If anything goes wrong during the test, rebooting the instance from the Oracle Console removes everything WireGuard added.

## Part 0: Safety net (do this first)

Run these on the server.

**1. Give the `ubuntu` user a password.** Your restore probably removed the one you set before. This password is what lets you log in through Oracle's Cloud Shell console if SSH ever stops working. Without it, you only had the restore option last time.
```bash
sudo passwd ubuntu
```

**2. Check your network card's name:**
```bash
ip route show default
```
Note the name after `dev`. It should be `enp0s6`. If it's different, use your name everywhere this guide says `enp0s6`.

**3. Leave `rules.v4` alone for now.** It's the file your server ran fine with for months, and WireGuard doesn't need it. Don't install `iptables-persistent`, and don't run any `netfilter-persistent` command.

## Part 1: Open the port in Oracle Cloud

The rule may still be there from last time. In the Oracle Console, open your instance's **Networking** tab, then the subnet, then its **Security List**. Make sure this ingress rule exists, and add it if it doesn't:
- Source CIDR: `0.0.0.0/0`
- IP Protocol: **UDP**
- Destination port: `51820`

If your instance uses a Network Security Group, the rule must be there too.

## Part 2: Set up the server

Run everything in this part as root:

```bash
sudo -i
apt update && apt install -y wireguard qrencode
umask 077
cd /etc/wireguard
```

**1. Create the server keys and config:**
```bash
wg genkey | tee server.key | wg pubkey > server.pub

cat > wg0.conf <<EOF
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
MTU = 1420
PrivateKey = $(cat server.key)
PostUp = /etc/wireguard/fw.sh up
PostDown = /etc/wireguard/fw.sh down
EOF
```
- `MTU = 1420`: Oracle's network uses very large packets (MTU 9000), and WireGuard would copy that size. Packets that big get dropped on the internet, so some websites would hang.
- No `SaveConfig`: that setting overwrote your edits last time.
- `10.8.0.x` is separate from Oracle's `10.0.0.x` network, so the two don't collide like they did last time.

**2. Create the firewall script.** WireGuard runs it to add its rules when it starts and remove them when it stops.
```bash
cat > fw.sh <<'EOF'
#!/bin/sh
# Called by wg-quick: "up" adds the rules, "down" removes them.
WAN=enp0s6           # Oracle network card (from: ip route show default)
VPN=10.8.0.0/24
[ "$1" = up ] && OP=-I || OP=-D
iptables $OP INPUT -p udp --dport 51820 -j ACCEPT
iptables $OP INPUT -i wg0 -j ACCEPT
iptables $OP FORWARD -i wg0 -j ACCEPT
iptables $OP FORWARD -o wg0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
iptables -t nat $OP POSTROUTING -s $VPN -o $WAN -j MASQUERADE
EOF
chmod 700 fw.sh
```
`-I` puts these rules at the top of each chain, above Oracle's REJECT lines. That ordering was the reason your internet didn't work through the VPN last time.

**3. Turn on IP forwarding.** This lets the server pass your traffic on to the internet.
```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-wireguard.conf
sysctl --system
```

**4. Start it as a test only:**
```bash
wg-quick up wg0
wg show
```
Open a **new** terminal on your PC and SSH to `<public-IP-of-your-server>` as usual.
- **If SSH works**, make WireGuard start at every boot:
  ```bash
  wg-quick down wg0
  systemctl enable --now wg-quick@wg0
  ```
- **If it doesn't work**, run `wg-quick down wg0`. If you can't even get that far, reboot the instance from the Oracle Console. WireGuard isn't set to start at boot yet, so a reboot removes everything it added.

**5. Show the server's public key.** Copy it for Part 3.
```bash
cat /etc/wireguard/server.pub
```

## Part 3: Windows client

1. If the old **My-Oracle-Cloud-at-Osaka** tunnel is still in the WireGuard app, delete it.
2. Click the arrow next to **Add Tunnel**, choose **Add empty tunnel…**, and name it `oracle-osaka`. The app creates this PC's private key, and that key never leaves your PC.
3. Copy the **Public key** shown at the top of the window. You'll paste it on the server in step 5.
4. Below the `PrivateKey` line, add:
   ```ini
   Address = 10.8.0.2/32
   DNS = 1.1.1.1, 8.8.8.8

   [Peer]
   PublicKey = <server.pub from Part 2, step 5>
   Endpoint = <public-IP-of-your-server>:51820
   AllowedIPs = 0.0.0.0/0, ::/0
   PersistentKeepalive = 25
   ```
   This sends all your traffic through Osaka. If you only want to reach the server, use `AllowedIPs = 10.8.0.0/24` instead.
5. On the server, register this PC. Open the config:
   ```bash
   sudo nano /etc/wireguard/wg0.conf
   ```
   Add this at the bottom:
   ```ini
   [Peer]
   # Windows PC
   PublicKey = <public key from the Windows app>
   AllowedIPs = 10.8.0.2/32
   ```
   Save, then restart WireGuard:
   ```bash
   sudo systemctl restart wg-quick@wg0
   ```
6. Click **Activate** in the app.

## Part 4: Android client (with a QR code)

On the server:
```bash
sudo -i
cd /etc/wireguard && umask 077
wg genkey | tee phone.key | wg pubkey > phone.pub

cat > phone.conf <<EOF
[Interface]
PrivateKey = $(cat phone.key)
Address = 10.8.0.3/32
DNS = 1.1.1.1, 8.8.8.8

[Peer]
PublicKey = $(cat server.pub)
Endpoint = <public-IP-of-your-server>:51820
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
EOF

cat >> wg0.conf <<EOF

[Peer]
# Android phone
PublicKey = $(cat phone.pub)
AllowedIPs = 10.8.0.3/32
EOF

systemctl restart wg-quick@wg0
qrencode -t ansiutf8 < phone.conf
```
1. Install **WireGuard** from the Play Store.
2. In the app, tap **+**, then **Scan from QR code**, and scan the code in your terminal. Enlarge the terminal window if the code doesn't fit.
3. Delete the phone's private key from the server:
   ```bash
   shred -u phone.key phone.conf
   ```

For each extra device, repeat Part 4 with a new file name and the next address (`10.8.0.4`, `10.8.0.5`, …).

## Part 5: Test

- **On the server:** `sudo wg show` should list each device with a recent "latest handshake" and data received *and* sent.
- **On the client:** open **ifconfig.me** in a browser. It should show `<public-IP-of-your-server>`.
- **While the VPN is on,** SSH with `ssh ubuntu@10.8.0.1`. The public IP won't work through the tunnel.
- **Test rAthena** too. WireGuard doesn't touch Docker's rules, so it should work exactly as before.

## If something goes wrong

| Symptom | Check |
|---|---|
| No "latest handshake" | Run `sudo iptables -vnL INPUT \| grep 51820`. If the packet count stays at 0, the Oracle security list is blocking the port. If it's rising, recheck the keys and the Endpoint. |
| Handshake works but no internet | Run `sysctl net.ipv4.ip_forward` (should be 1) and `sudo iptables -t nat -vnL POSTROUTING`. The MASQUERADE packet count should rise while you browse. |
| Some websites hang | Add `MTU = 1380` under `[Interface]` on the client. |

## Rules for the future

1. **Never run `sudo netfilter-persistent save`.** It saves Docker's and WireGuard's temporary rules into `rules.v4`, which is what broke things last time.
2. **Never put WireGuard rules into `rules.v4`.** `fw.sh` already handles them.
3. **Once WireGuard works, take a new boot volume backup.** Then your restore point includes it.

Later, if you want to clean up `rules.v4` with the file I made from your rules, use the `iptables-apply` steps from before so it can undo itself if something goes wrong. That cleanup is optional; WireGuard doesn't need it. If any step prints an error, paste it here.