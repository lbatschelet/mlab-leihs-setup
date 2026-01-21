# mLAB-Leihs-Setup

> Date: 2026-01-21
> Author: Lukas Batschelet

Replace all placeholders in angle brackets (e.g. `<SERVER_IP>`, `<DOMAIN>`).

This document provides a deployment procedure for a Leihs instance. It uses the official `leihs-instance` template and installs tooling via Homebrew and asdf.

## Target System

Supported OS: 

- Debian 11 (bullseye)
- Ubuntu 20.04/22.04.


Root SSH access is required.

## Control Machine (local VM)

The documentation expects a clean Linux VM as control machine to install Leihs and then deploy it to the server.

### 1) Ensure sudo (run as root once)

```
apt update
apt install -y sudo
usermod -aG sudo <USER>
```

Re-login as the normal user:

```
su - <USER>
```

### 2) Ensure git

```
sudo apt update
sudo apt install -y git
```

### 3) Install system packages

```
sudo apt update
sudo apt install -y \
  build-essential bzip2 git curl libffi-dev libncurses5-dev libncursesw5-dev \
  libpq-dev libreadline-dev libsqlite3-dev libssl-dev python3-dev ruby \
  ruby-dev shared-mime-info zlib1g-dev \
  libbz2-dev liblzma-dev tk-dev xz-utils libyaml-dev
```

### 4) Install Homebrew (Linux)

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the installer prompt (press ENTER to continue), then:

```
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

### 5) Install asdf (current version via Homebrew)

```
brew install asdf
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc
echo '. "$(brew --prefix asdf)/libexec/asdf.sh"' >> ~/.bashrc
source ~/.bashrc
asdf --version
```

### 6) Clone leihs-instance

```
git clone https://github.com/leihs/leihs-instance.git
cd leihs-instance
git submodule update --init --recursive
```

Expected: a `leihs/` subdirectory exists.

### 7) Set up SSH key (recommended)

```
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@<SERVER_IP>
ssh root@<SERVER_IP> "echo OK"
```

Expected: you will be asked for the root password during `ssh-copy-id`. After
that, the test command prints `OK` without a password prompt.



### 8) Configure hosts and variables (in leihs-instance)

```
cd ~/leihs-instance
```

Change `hosts.yml`:

```
cat > hosts.yml <<'YAML'
leihs_server:
  hosts:
    leihs-server:
      ansible_host: <SERVER_IP>
      ansible_user: root
YAML
```

Change `host_vars/leihs-server.yml`:

```
mkdir -p host_vars
cat > host_vars/leihs-server.yml <<'YAML'
leihs_external_hostname: <DOMAIN>
leihs_external_base_url: "https://<DOMAIN>"
leihs_send_mails: Yes
db_backup_nightly_enabled: No
YAML
```

Variable meaning:

- `ansible_host`: server IP or hostname
- `ansible_user`: SSH user (`root`)
- `leihs_external_hostname`: public DNS name
- `leihs_external_base_url`: full external URL (http/https)
- `leihs_send_mails`: Yes to enable mail
- `db_backup_nightly_enabled`: nightly DB backups

If you set `https://`, TLS must be configured on the server (see below).

### TLS (optional, before deploy)

If you want HTTPS from day one, issue the certificate on the server **before**
running the deploy and then add the TLS block to `host_vars/leihs-server.yml`.

On the server:

```
ssh root@<SERVER_IP>
certbot certonly --standalone -d <DOMAIN>
```

Exit the SSH session:

```
exit
```

On the control machine, append the TLS block:

```
cd ~/leihs-instance
cat >> host_vars/leihs-server.yml <<'YAML'
leihs_virtual_hosts:
  - hostname: "<DOMAIN>"
    ip: "*"
    ssl_certificate_file: /etc/letsencrypt/live/<DOMAIN>/fullchain.pem
    ssl_certificate_key_file: /etc/letsencrypt/live/<DOMAIN>/privkey.pem
    force_redirect_to_https: yes
YAML
```

### 10) Deploy

```
./bin/demo-leihs-deploy
```
