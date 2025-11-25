# Pi-Hole Setup Guide

Assumes Pi-Hole is installed on Ubuntu 24.04 desktop.

## Pi-Hole Software

TODO

## Unbound

TODO

## SSH

There are three things we need to do:

1. Allow SSH via the server's firewall (UFW)
1. Modify network hardware / VLAN firewall rules
1. Ensure the SSH daemon is running

Since this assumes homelab, we're going to first user/pass auth over SSH to get into the pi-hole remotely. 


### Get SSH up and running

Let's check and see if SSH is running:

```bash
sudo systemctl status ssh
```

If not running:

```bash
sudo systemctl enable --now ssh
```

If it works, test it:

```bash
ssh youruser@PIHOLE_IP
```

And if the login works, move to the firewall rules. 

However, you could also get an error like this:

```
Unit ssh.service could not be found
```

That means OpenSSH server is not installed on the Pi-Hole box. This is common if one installed minimal Ubuntu or a Pi-Hole appliance image. The fix is easy:

#### Step 1: Install the SSH Server
```bash
sudo apt update
sudo apt install openssh-server
```

#### Step 2: Start and enable SSH
```bash
sudo systemctl enable --now ssh
```

Verify:

```bash
systemctl status ssh
```

Look for:

```
Active: active (running)
```

#### Step 3: Confirm SSH is listening

```bash
sudo ss -tulpn | grep ssh
```

Expected output:


```
LISTEN 0 128 0.0.0.0:22 ...
LISTEN 0 128 [::]:22 ...
```

#### Step 4: Allow SSH through Ubuntu Firewall

Check if UFW is active:

```bash
sudo ufw status
```

If yes:

```bash
sudo ufw allow 22/tcp
sudo ufw reload
```

If you want to restrict to an admin VLAN or specific IP address range:

```bash
sudo ufw allow from 192.168.X.0/24 to any port 22 proto tcp
```

#### Step 5: Allow SSH through network firewall (if connecting to Pi-Hole from a separate VLAN)

This is useful if you have your Pi-Hole on one VLAN and devices on other VLANs. Perhaps your IoT devices are on one VLAN, work computers on another VLAN, and gaming PC(s) on another VLAN.

Typical rule:

**Device** > **Firewall** > **LAN IN**

Rule:

* **Action**: ACCEPT
* **From**: Your client VLAN
* **To**: Pi-Hole IP
* **Port**: 22
* **Place above**: Any "Deny inter-VLAN" rules

If pings work but SSH times out then this rule is necessary.

#### Step 6: Test SSH

From a client:

```bash
ssh username@PIHOLE_IP
```

This should work. Move on to the next step if it does.

If it doesn't work:
* Timeout = your network firewall is likely blocking it
* Refused = UFW misconfigured or sshd is not listening on correct interface

### Disable Password Auth

The above method allows a user/pass auth to the PiHole over SSH. This is insecure. We need to disable password auth and move to SSH keys.

This guide assumes you have an SSH key. If not, a future version of this guide will have steps; until then, I recommend an Internet search for how to create an SSH key.

Before proceeding, ensure you can log into the Pi-Hole via SSH with username/password.

Next, check and see if **on your client** you have keys:

```bash
ls -l ~/.ssh
```

Look for `id_ed25519` + `id_ed25519.pub`.

You could also have a custom key you made for something else, like git-based SSH access.

If your SSH key looks like this:

```bash
~/.ssh/id_ed25519.pub
```

Then use that. If it doesn't look like this, then substitute your file name for this one in the commands below.

Preview the key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Expected output:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... your_email@domain
```

Now SSH into the Pi-Hole:

```bash
ssh username@PIHOLE_IP
```

On the Pi-Hole:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

This ensures the correct permissions are set so OpenSSH will trust it.

Next, on your _client_ device, not the Pi-Hole, run:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub username@PIHOLE_IP
```

What this does:
* Opens a normal password-based SSH login
* Appends your public key into: `~/.ssh/authorized_keys`
* Fixes permissions automatically

Expected output:

```
Number of key(s) added: 1
```

Now log into the Pi-Hole:

```bash
ssh username@PIHOLE_IP
```

You should get logged in _without a password_. If you're prompted for a password then something isn't right. Stop here and debug.

I like to force a safe test:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no username@PIHOLE_IP
```

This way, if it succeeds, I know key auth is working and safe to enforce. And if it fails, I can still use normal SSH because we haven't (yet) disabled password auth.

### SSH Hardening

Now that you've enabled SSH key auth and verified it works, it's time to disable password auth and take additional steps to harden SSH.

Login to the Pi-Hole over SSH.

Open:

```bash
sudo nano /etc/ssh/sshd_config
```

Set these:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
ChallengeResponseAuthentication no
PubkeyAuthentication yes
AuthenticationMethods publickey
```

Recommend noting in the file what you changed, why, and on what date.

Save and restart SSH:

```bash
sudo systemctl restart ssh
```

Again, on the _client_, log in:

```bash
ssh username@PIHOLE_IP
```

You should never see a password prompt.

At this point, your SSH is set to only accept connections from a specific IP address or range on port 22, on both UFW (server firewall) and the network appliance's firewall, and enforces SSH key logins - never username/passwords.


## HTTPS certificates

Select an internal hosthame. For example: `pihole.home.arpa`.

We'll assume Pi-Hole is running on v6, meaning no lighthttpd and the UI is accessible at `http://192.168.x.x/admin`.

### Step 1: Create your internal CA

This should be done on your workstation - not the Pi-Hole.

```bash
mkdir -p ~/homelab-ca/{certs,private}
cd ~/homelab-ca

# Generate CA private key
openssl genrsa -out private/homelab-ca.key 4096
chmod 600 private/homelab-ca.key

# Generate self-signed CA certificate (valid ~10 years)
openssl req -x509 -new -nodes \
  -key private/homelab-ca.key \
  -sha256 -days 3650 \
  -out certs/homelab-ca.crt \
  -subj "/CN=Homelab Root CA"
```

You’ll later install `homelab-ca.crt` on your clients so they trust anything signed by this CA.

### Step 2: Generate key + CSR on the Pi-Hole

We need to create a key and CSR on the Pi-Hole so the private key never leaves that box.


```bash
sudo mkdir -p /etc/pihole/tls
sudo chmod 750 /etc/pihole/tls
sudo chown root:pihole /etc/pihole/tls
```

Now create an OpenSSL config with SANs:

```bash
sudo nano /etc/pihole/tls/pihole-openssl.cnf
```

Enter:

```ini
[ req ]
default_bits       = 2048
prompt             = no
default_md         = sha256
req_extensions     = v3_req
distinguished_name = dn

[ dn ]
CN = pihole.home.arpa

[ v3_req ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = pihole.home.arpa
IP.1  = 192.168.1.50
```

Be sure to replace the `192.168.1.50` with your Pi-Hole's IP address.

Save and exit.

Run:

```bash
sudo -i
cd /etc/pihole/tls

sudo openssl genrsa -out pihole.key 2048
sudo chmod 600 pihole.key

sudo openssl req -new \
  -key pihole.key \
  -out pihole.csr \
  -config pihole-openssl.cnf
```

When you do an `ls -l` in this directory you should see something like this:

```
total 12
-rw-r--r-- 1 root root  269 Nov xx 21:xx pihole-openssl.cnf
-rw-r--r-- 1 root root  972 Nov xx 21:xx pihole.csr
-rw------- 1 root root 1704 Nov xx 21:xx pihole.key
```

Type the following to exit the sudo interactive mode:

```bash
exit
```

### Step 3: Sign the CSR with your CA (on your workstation)

Copy the CSR (and config for convenience) to your CA machine:

```bash
cd ~/homelab-ca

 ssh <piuser>@192.168.1.50 "echo '<your-password>' | sudo -S cat /etc/pihole/tls/pihole.csr" > pihole.csr
 ssh <piuser>@192.168.1.50 "echo '<your-password>' | sudo -S cat /etc/pihole/tls/pihole-openssl.cnf" > pihole-openssl.cnf
```

Replace `<piuser>` with your SSH username, `<your-password>` with the SSH username's password, and `192.168.1.50` with the IP address of the Pi-Hole.

> Critically, include a space at the beginning of this command so the password is not retained in shell history. All commands prepended with a space are not logged by bash/zsh.

You now have `pihole.csr` and `pihole-openssl.cnf` on your CA machine.

Next, sign the CSR with your CA:

```bash
cd ~/homelab-ca

openssl x509 -req \
  -in pihole.csr \
  -CA certs/homelab-ca.crt \
  -CAkey private/homelab-ca.key \
  -CAcreateserial \
  -out pihole.crt \
  -days 825 \
  -sha256 \
  -extensions v3_req \
  -extfile pihole-openssl.cnf
```

You now have `pihole.crt`. That's your Pi-hole’s leaf cert, signed by your internal CA.

Copy both the leaf crt and CA root back to the Pi-Hole:

```bash
scp pihole.crt <piuser>@192.168.1.50:/home/<piuser>
scp certs/homelab-ca.crt <piuser>@192.168.1.50:/home/<piuser>
```

These went into the Pi-Hole's home directory. We couldn't write them to the right folder with scp. To fix this, move them to the right folder in a Pi-Hole SSH session.

```bash
ssh <piuser>@192.168.1.50
```

On the Pi-Hole:

```bash
sudo mv /home/<piuser>/pihole.crt /etc/pihole/tls/
sudo chown root:pihole /etc/pihole/tls/pihole.crt
sudo chmod 644 /etc/pihole/tls/pihole.crt

sudo mv /home/<piuser>/homelab-ca.crt /etc/pihole/tls/
sudo chown root:pihole /etc/pihole/tls/homelab-ca.crt
sudo chmod 644 /etc/pihole/tls/homelab-ca.crt
```

### Step 4: Build the PEM bundle for Pi-Hole's webserver

The Pi-Hole's embedded web server expects a single PEM file containing both the cert and private key.

Back on the **Pi-Hole**:

```bash
sudo -i
bash -c 'cat pihole.crt pihole.key > pihole.pem'
chmod 600 pihole.pem
chown pihole:pihole pihole.pem pihole.key pihole.crt homelab-ca.crt 2>/dev/null || \
  chown root:root pihole.pem pihole.key pihole.crt homelab-ca.crt
```

We’re going to point Pi-hole at `/etc/pihole/tls/pihole.pem`.

### Step 5: Inform Pi-Hole about the PEM file

Pi-hole v6’s webserver is controlled via the `[webserver]` and `[webserver.tls]` sections in `/etc/pihole/pihole.toml`, or, more conveniently, via `pihole-FTL --config`.

```bash
sudo pihole-FTL --config webserver.tls.cert="/etc/pihole/tls/pihole.pem"
```
Or you can update the `toml` file at `/etc/pihole/pihole.toml`. (Do this if you run into any errors running the `pihole-FTL` command.)

Change the `validity` from it's default of 47 to 0.

Change `port` from its default of `"8080o,443os,[::]:8080o,[::]:443os" ### CHANGED, default = "80o,443os,[::]:80o,[::]:443os"` to `"8080r,443s,[::]:8080r,[::]:443s" ### CHANGED, default = "80r,443s,[::]:80r,[::]:443s"`

Restart FTL:

```bash
sudo systemctl restart pihole-FTL
```

Check logs if anything fails:

```bash
sudo journalctl -u pihole-FTL -n 100 --no-pager
```

At this point, you should be able to point to the Pi-Hole's IP address over HTTPS instead of HTTP. However, you will get a self-signed certificate warning when you do this because the CA hasn't been installed on the client(s).

### Step 6: Set up a local DNS record in Pi-Hole

In the Pi-Hole UI:

1. Navigate to **Settings**
1. Open **Local DNS**
1. Add a new record:

* Domain: `pihole.home.arpa`
* IP Address: `192.168.1.50`

On the **Pi-Hole** box, restart FTL:

```bash
sudo systemctl restart pihole-FTL
```

That way, devices automatically resolve `pihole.home.arpa` to your Pi-hole’s LAN IP.

### Step 7: Install your CA on clients

We'll assume you have Fedora Workstation with Firefox and Chromium installed on it.

First, copy the CA to the right directory.

```bash
cd ~/homelab-ca/certs
sudo cp homelab-ca.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust
```

Now verify:

```bash
trust list | grep -i homelab
```

If you see your “Homelab Root CA” entry then the system is good.


### Install CA into Firefox
Firefox, however, is more complex because it does not use system trust by default. Instead, Firefox maintains its own certificate database (`cert9.db`) inside of your profile.

1. Open Firefox
1. Visit:

```arduino
about:preferences#privacy
```

3. Scroll to **Security** > **Certificates**
1. Click **View Certificates**
1. Go to **Authorities** tab
1. Select **Import**
1. Select the `homelab-ca.crt` file
1. Check: "Trust this CA to identify websites"
1. Click **OK**
1. Restart Firefox.

### Force TLS 1.3 only

Run this on Pi-Hole:

```bash
sudo pihole-FTL --config webserver.advancedOpts '["ssl_protocol_version=5"]'
```

This forces TLS 1.3 **only**.

Verify:

```bash
sudo pihole-FTL --config webserver.advancedOpts
```

> Note, this _should_ force TLS 1.3, but I have seen TLS 1.2 still succeed when forcing a 1.2 connection. I'll update when I can figure out what's going on.

### Tighten ACLs

Allow only a specific VLAN or IP range to connect:

```bash
sudo pihole-FTL --config webserver.acl '+192.168.x.0/24'
```

