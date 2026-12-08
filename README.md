# Run Claude Code in a VirtualBox VM Through a VPS Proxy

This guide describes a network setup for running Claude Code inside a VirtualBox guest VM while routing the guest's HTTP and HTTPS traffic through a VPS.

The setup uses:

- **SSH dynamic port forwarding** to create a local SOCKS5 proxy connection to the VPS.
- **Privoxy** on the host machine to expose that SOCKS5 connection as an HTTP proxy.
- A **VirtualBox Host-only Adapter** so the guest VM can reach Privoxy on the host without exposing the proxy to the public network.

> **Important:** This is a network-routing guide, not a way to reverse an account-level suspension or override a service's access rules. Use it only where you are authorized to access the service, and review the service's terms and applicable laws. A different network route does not guarantee that an account or service will be available.

## 1. How the setup works

```text
Claude Code
    |
    | HTTP_PROXY / HTTPS_PROXY
    v
VirtualBox guest VM
    |
    | VirtualBox Host-only network
    v
Host machine: Privoxy (HTTP proxy :9051)
    |
    | SOCKS5 forwarding
    v
Host machine: SSH dynamic tunnel (SOCKS5 :1080)
    |
    | encrypted SSH connection
    v
VPS
    |
    v
Internet
```

In this guide, **Privoxy and the SSH tunnel run on the host machine**, not inside the guest VM or on the VPS. The VPS is the SSH destination and provides the public network exit point.

## 2. Requirements

- A Linux host machine (the optional desktop proxy commands below use GNOME).
- Oracle VirtualBox installed.
- A Linux guest VM.
- A VPS that you are authorized to access over SSH.
- SSH access to the VPS. SSH key authentication is recommended.
- `sudo` access on the host and guest.

Examples below use these values. Replace them with your actual values:

| Setting | Example | Meaning |
|---|---|---|
| `VPS_IP` | `203.0.113.10` | Public IP address of your VPS |
| `SSH_USER` | `proxyuser` | SSH account on the VPS |
| `HOST_ONLY_IP` | `192.168.56.1` | Host's IP on the VirtualBox Host-only network |
| `HOST_ONLY_SUBNET` | `192.168.56.0/24` | Host-only network subnet |
| `SOCKS_PORT` | `1080` | Local SSH SOCKS5 port |
| `PRIVOXY_PORT` | `9051` | Privoxy HTTP proxy port |

The IP addresses above are examples. Check your VirtualBox Host-only network settings and use the actual host address and subnet.

## 3. Prepare the VPS

Connect to your VPS from the host:

```bash
ssh SSH_USER@VPS_IP
```

Update the package lists and installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Set the VPS timezone to UTC if you want consistent timestamps in logs:

```bash
sudo timedatectl set-timezone UTC
```

Make sure the SSH server is running and reachable. You do **not** need to install Privoxy on the VPS for the architecture described in this guide.

## 4. Configure the host machine

The following commands run on your **Linux host**, not in the guest VM.

### 4.1 Install Privoxy

```bash
sudo apt update
sudo apt install -y privoxy
```

Back up the existing configuration:

```bash
sudo cp /etc/privoxy/config /etc/privoxy/config.bak
```

Copy the repository's `privoxy_config.txt` to the Privoxy configuration path:

```bash
sudo cp privoxy_config.txt /etc/privoxy/config
```

Before restarting Privoxy, edit the configuration and replace the example host-only address and subnet with the values from your VirtualBox network:

```bash
sudo nano /etc/privoxy/config
```

In particular, verify the `listen-address` and `permit-access` directives. The proxy should listen on loopback and the host-only interface, and allow only loopback plus the guest's host-only subnet. Do not expose an unauthenticated proxy on a public interface.

Restart and enable Privoxy:

```bash
sudo systemctl restart privoxy
sudo systemctl enable privoxy
sudo systemctl status privoxy
```

The service should show as `active (running)`.

### 4.2 Create the SSH SOCKS5 tunnel

Open a terminal on the **host machine** and run:

```bash
ssh -N -D 127.0.0.1:1080 \
  -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=60 \
  -o ServerAliveCountMax=3 \
  SSH_USER@VPS_IP
```

Keep this process running while you use the proxy. The `-D` option creates a local SOCKS5 proxy on `127.0.0.1:1080`; SSH forwards its traffic through the VPS.

For unattended use, you can later configure a managed SSH service or a tool such as `autossh`. Do not run multiple tunnels on the same local port.

### 4.3 Test the SSH tunnel

Open a second host terminal and run:

```bash
ss -lntp | grep ':1080'
curl --socks5-hostname 127.0.0.1:1080 https://ifconfig.me
```

The first command should show a listener on `127.0.0.1:1080`. The second should return the public IP address seen by the remote service, which should normally be the VPS's public egress IP.

If the command fails, check the SSH connection, VPS firewall, SSH server configuration, and whether port `1080` is already in use.

### 4.4 Test Privoxy on the host

Check that Privoxy is listening on the configured port:

```bash
ss -lntp | grep ':9051'
```

Then test it from the host. If Privoxy listens on `127.0.0.1:9051` as well as the host-only interface, use:

```bash
curl -x http://127.0.0.1:9051 https://ifconfig.me
```

If you bind Privoxy only to the host-only address, use that address instead:

```bash
curl -x http://HOST_ONLY_IP:9051 https://ifconfig.me
```

The returned public IP should match the VPS egress IP.

## 5. Configure VirtualBox networking

Power off the guest VM before changing its network settings.

1. Open the VM's **Settings**.
2. Select **Network**.
3. Enable an adapter and set **Attached to** to **Host-only Adapter**.
4. Select the correct Host-only network.
5. Start the VM.

A Host-only Adapter allows the guest to communicate with the host. It does not automatically provide the guest with ordinary internet access; in this setup, the guest reaches the internet through the host's Privoxy proxy.

If the guest also needs a separate network connection for other purposes, configure an additional adapter deliberately and review which traffic it can carry.

## 6. Configure the guest VM

Run these commands inside the **guest VM**:

```bash
sudo apt update
sudo apt upgrade -y
sudo timedatectl set-timezone UTC
```

Set the proxy environment variables, replacing `HOST_ONLY_IP` with the host's Host-only Adapter address:

```bash
export HTTP_PROXY="http://HOST_ONLY_IP:9051"
export HTTPS_PROXY="http://HOST_ONLY_IP:9051"
export ALL_PROXY="http://HOST_ONLY_IP:9051"

export http_proxy="$HTTP_PROXY"
export https_proxy="$HTTPS_PROXY"
export all_proxy="$ALL_PROXY"

export NO_PROXY="localhost,127.0.0.1"
export no_proxy="$NO_PROXY"
```

For example, if the host's Host-only address is `192.168.56.1`, use `http://192.168.56.1:9051`.

To make these variables available in future Bash sessions, add the exports to `~/.bashrc`:

```bash
nano ~/.bashrc
```

Then reload the file:

```bash
source ~/.bashrc
```

Ensure that the port in the guest's proxy URL matches the port configured in Privoxy.

## 7. Verify the complete route from the guest

With the SSH tunnel still running on the host and Privoxy active, run these commands inside the guest VM:

```bash
curl -x http://HOST_ONLY_IP:9051 https://ifconfig.me
```

The output should be the VPS's public egress IP.

You can also test using the environment variables:

```bash
curl https://ifconfig.me
```

If the explicit `-x` test works but the second test does not, check that the proxy environment variables are set in the current shell:

```bash
env | grep -i proxy
```

## 8. Launch Claude Code

Launch Claude Code from the same guest terminal session in which the proxy variables are set:

```bash
claude
```

If you use a project-specific launcher script, make sure it inherits the proxy environment. For example:

```bash
#!/usr/bin/env bash
set -e

export HTTP_PROXY="http://HOST_ONLY_IP:9051"
export HTTPS_PROXY="http://HOST_ONLY_IP:9051"
export ALL_PROXY="http://HOST_ONLY_IP:9051"

export http_proxy="$HTTP_PROXY"
export https_proxy="$HTTPS_PROXY"
export all_proxy="$ALL_PROXY"

export NO_PROXY="localhost,127.0.0.1"
export no_proxy="$NO_PROXY"

export TZ=UTC
export CLAUDE_CODE_ENABLE_TELEMETRY=0
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
export DISABLE_TELEMETRY=1
export DISABLE_BUG_COMM=1
export DISABLE_ERROR_REPORTING=1
export CLAUDE_CODE_DISABLE_FEEDBACK_SURVE=1
export COLORTERM=xterm

exec claude "$@"
```

Save it as `start-claude.sh`, replace `HOST_ONLY_IP`, and make it executable:

```bash
chmod +x start-claude.sh
./start-claude.sh
```

Only add Claude Code-specific environment variables when they are documented for the version you have installed. Unrecognized variables may simply be ignored.

## 9. Optional: Use Privoxy as the host's GNOME system proxy

This step is optional and affects applications on the **host desktop**. It is not required for the guest VM, which uses its own proxy environment variables.

If Privoxy is reachable at `127.0.0.1:9051`, set the GNOME proxy:

```bash
gsettings set org.gnome.system.proxy mode 'manual'
gsettings set org.gnome.system.proxy.http host '127.0.0.1'
gsettings set org.gnome.system.proxy.http port 9051
gsettings set org.gnome.system.proxy.https host '127.0.0.1'
gsettings set org.gnome.system.proxy.https port 9051
```

Inspect the settings:

```bash
gsettings list-recursively org.gnome.system.proxy
```

To disable the GNOME system proxy:

```bash
gsettings set org.gnome.system.proxy mode 'none'
```

## 10. Troubleshooting

### Privoxy is not running

```bash
sudo systemctl status privoxy
sudo journalctl -u privoxy -n 100 --no-pager
```

Check the configuration syntax and confirm that the configured listen address exists on the host.

### Port 1080 is not listening

```bash
ss -lntp | grep ':1080'
```

Make sure the SSH tunnel command is still running and that no other process is using the port.

### The guest cannot connect to Privoxy

Check the guest's network address and the host's Host-only interface:

```bash
ip addr
```

On the host, verify that Privoxy is listening on the Host-only IP and that `permit-access` includes the guest's Host-only subnet. Also check host firewall rules.

### The proxy works on the host but not in the guest

- Confirm the VM is attached to the intended Host-only Adapter.
- Confirm `HOST_ONLY_IP` is the host's address on that adapter, not `127.0.0.1`.
- Confirm the guest uses the same port configured in Privoxy.
- Confirm that the Privoxy access rule allows the guest's source address.

### The guest's public IP is not the VPS IP

Test each layer separately:

1. Test the SSH SOCKS5 tunnel on the host with `curl --socks5-hostname`.
2. Test Privoxy on the host with `curl -x`.
3. Test Privoxy from the guest with `curl -x`.
4. Check that the SSH tunnel is connected to the intended VPS.

### DNS or connection problems

Use `curl -v` to inspect the connection:

```bash
curl -v -x http://HOST_ONLY_IP:9051 https://ifconfig.me
```

The SSH SOCKS5 tunnel is created with `-D`; the Privoxy configuration forwards requests to that local SOCKS5 endpoint. Keep the tunnel running for the entire session.

## 11. Security notes

- Use SSH key authentication and a non-root VPS account where possible.
- Keep the SSH tunnel bound to `127.0.0.1`; do not bind the SOCKS5 port to all interfaces.
- Bind Privoxy to loopback and the host-only interface, and restrict `permit-access` to loopback plus the actual Host-only subnet.
- Do not expose Privoxy or the SOCKS5 port to the public internet.
- Keep the VPS and host packages updated.
- Avoid putting credentials, private keys, or personal access tokens in this repository.
- The example IP addresses and network ranges must be adapted to your own VirtualBox configuration.

## Files

- [`privoxy_config.txt`](./privoxy_config.txt) — example Privoxy configuration used by this setup.

## License

Choose and add a license before publishing this repository if you want to grant others explicit permission to use, modify, and redistribute the project.
