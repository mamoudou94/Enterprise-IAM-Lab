# IAM-015A — Keycloak Infrastructure Deployment

**BarryTech Enterprise IAM Lab**  
**Date:** December 24, 2026  
**Prerequisites:** IAM-014 — Lifecycle Workflows; an existing Ubuntu Server with sudo and console access. AD domain join is not required.  
**Status:** Keycloak infrastructure deployed and HTTPS administration validated; SAML federation and Grafana deployment are next.

## 1. Objective

I installed Docker Engine and Compose on an existing standalone Ubuntu application server and deployed Keycloak backed by PostgreSQL. I integrated internal AD DNS, issued a TLS certificate from a private lab CA, and configured Nginx for trusted HTTPS. The environment provides a reusable foundation for enterprise identity federation with Microsoft Entra ID.

This runbook records the working configuration and a clean-build sequence, not every intermediate troubleshooting attempt. Replace example credentials with unique secrets. Commands labeled Ubuntu run on SRV-APP01 unless stated otherwise; Windows commands run on the indicated Windows workstation.

## 2. Architecture

```mermaid
flowchart TD
    W["Windows lab workstation"] -->|"HTTPS 443"| N["Nginx on SRV-APP01"]
    W -.->|"Internal DNS via NRPT"| D["DC01 and DC02"]
    N -->|"HTTP via 127.0.0.1:8080"| K["Keycloak container"]
    K -->|"PostgreSQL TCP 5432 on Docker network"| P["PostgreSQL 17"]
    P --> V["Persistent named volume"]
    C["BarryTech Lab Root CA"] -.->|"Signs TLS certificate"| N
    C -.->|"Public CA certificate trusted"| W
    E["Microsoft Entra ID — future SAML IdP"] -.-> K
```

### Environment configuration

| Component | Configuration |
|---|---|
| Server hostname | `srv-app01` |
| Operating system | Ubuntu Server 26.04.1 LTS |
| IP address | `192.168.1.150/24` |
| Default gateway | `192.168.1.254` |
| DNS servers | `192.168.1.110`, `192.168.1.111` |
| Internal domain | `corp.barry-tech.com` |
| Container platform | Docker Engine and Docker Compose |
| Keycloak | 26.8.4 |
| Database | PostgreSQL 17 |
| Reverse proxy | Nginx |
| TLS certificate | Signed by BarryTech Lab Root CA |
| Application URL | `https://keycloak.corp.barry-tech.com` (internal network only) |

Do not publish TCP 443 or 22 to the Internet. Keycloak HTTP is loopback-bound; PostgreSQL has no host port mapping. The private CA is for lab use, not a production PKI.

## 3. Persistent networking and internal DNS

Start with an installed Ubuntu Server, local sudo access, and console access. Confirm that the static IP is unused and reserved or excluded from DHCP. Check the hostname, network interface, MAC address, and existing Netplan file before applying the configuration below. From the **server console**, not SSH, back up the existing file before changing it:

```bash
hostnamectl
ip -br addr
ip link show ens18
ls /etc/netplan/
timedatectl
```

Confirm the clock is synchronized for TLS and future SAML/OIDC. If the Netplan filename or NIC differs on your server, adapt the commands and YAML accordingly.

```bash
sudo cp /etc/netplan/00-installer-config.yaml /etc/netplan/00-installer-config.yaml.bak
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  ethernets:
    ens18:
      match:
        macaddress: "bc:24:11:3b:38:be"
      addresses:
        - 192.168.1.150/24
      nameservers:
        addresses:
          - 192.168.1.110
          - 192.168.1.111
        search:
          - corp.barry-tech.com
      ra-overrides:
        use-dns: false
      set-name: ens18
      routes:
        - to: default
          via: 192.168.1.254
```

**Rebuild note:** substitute the MAC of the actual interface if it differs. The router advertisement override suppresses extra IPv6 DNS servers (networkd backend) without disabling IPv6. Do not add public DNS servers to this internal interface; DC DNS forwarders resolve public names. If using a different Netplan renderer/version, verify support before applying.

```bash
sudo netplan generate
sudo netplan apply
ip -br addr
ip route
resolvectl status ens18
getent hosts google.com
getent hosts dc01.corp.barry-tech.com
```

The following DNS A records were manually created in DC01 DNS Manager > Forward Lookup Zones > corp.barry-tech.com > New Host (A or AAAA):

| Record | IP | Purpose |
|---|---|---|
| srv-app01 | 192.168.1.150 | Ubuntu host |
| keycloak | 192.168.1.150 | Keycloak HTTPS virtual host |

Grafana is not yet deployed; create its record when needed. Both DCs should resolve Keycloak. Test from a Windows domain workstation:

```powershell
Resolve-DnsName srv-app01.corp.barry-tech.com
Resolve-DnsName keycloak.corp.barry-tech.com -Server 192.168.1.110
Resolve-DnsName keycloak.corp.barry-tech.com -Server 192.168.1.111
```

## 4. Install supporting utilities and Docker

On Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget git nano ca-certificates dnsutils openssl
```

Install the official Docker repository (fresh host; check for conflicting distro Docker packages if not a fresh install):

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<REPO
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
REPO

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl status docker --no-pager
sudo docker --version
sudo docker compose version
sudo docker run --rm hello-world
```

Expected: Hello from Docker! The original test succeeded. Retain sudo-based administration rather than granting a user membership in the root-equivalent docker group.

## 5. Deploy Keycloak and PostgreSQL

### Project directory and credentials

```bash
mkdir -p ~/iam-lab/keycloak
cd ~/iam-lab/keycloak
umask 077
nano .env
```

```dotenv
POSTGRES_PASSWORD=REPLACE_WITH_UNIQUE_DB_PASSWORD
KEYCLOAK_ADMIN_PASSWORD=REPLACE_WITH_UNIQUE_TEMP_ADMIN_PASSWORD
```

Use strong, unique values; preferably alphanumeric/hex or correctly quoted Compose dotenv values. Do not reuse AD/Entra administrator passwords. Store secrets securely.

```bash
chmod 600 .env
printf '.env\n*.key\n*.p12\n*.pfx\n*.dump\n*.sql\n' > .gitignore
nano compose.yaml
```

### Initial compose.yaml — bootstrap phase

```yaml
services:
  postgres:
    image: postgres:17
    container_name: keycloak-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak -d keycloak"]
      interval: 10s
      timeout: 5s
      retries: 10

  keycloak:
    image: quay.io/keycloak/keycloak:26.8.4
    container_name: keycloak
    restart: unless-stopped
    command: start-dev
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: ${POSTGRES_PASSWORD}
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
    ports:
      - "127.0.0.1:8080:8080"
    depends_on:
      postgres:
        condition: service_healthy

volumes:
  postgres_data:
```

```bash
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs -f keycloak
```

Ctrl+C exits log viewing without stopping containers. Startup can take time. Verify Keycloak started and PostgreSQL is healthy. The named volume persists database contents across ordinary container replacement; it is not a backup. Never use `docker compose down -v` unless deliberately destroying lab data.

Open a separate PowerShell window (keep it running):

```powershell
ssh -N -L 8080:127.0.0.1:8080 djogo@192.168.1.150
```

Browse to http://localhost:8080 and sign in with the temporary admin credentials. This HTTP connection is only used through the SSH tunnel for initial setup.

### Permanent administration and realm

1. In the **master** realm, Users > Create new user. Create a dedicated local permanent administrator (suggested username adm.djogo; use your actual chosen username).
2. Credentials > Set password; set Temporary Off for the initial lab login. Role mapping > Assign role > Filter by realm roles > admin (global superuser). This is privileged; do not assign it to employee accounts.
3. Test the new account in a private browser window before deleting the bootstrap account. Confirm full administration access. The permanent login was confirmed; the final screenshot showed no bootstrap warning. Deletion itself was not separately captured.
4. Delete temporary admin after verifying permanent access; remove bootstrap variables from Compose and the temporary admin secret line from .env. Keep POSTGRES_PASSWORD.
5. Manage realms > Create realm, name barrytech, enabled On. Realm settings > General > Display name BarryTech. Keep user self-registration off; keep optional SCIM API, Organizations, UMA, fine-grained admin permissions off at this stage. No external IdP or application client has yet been configured.
6. Retain Require SSL External requests during bootstrap. Once HTTPS is verified, change to All requests as a recommended hardening step, then retest (not recorded as completed).

## 6. Create the private CA and Keycloak TLS certificate

A private CA was used because the lab had no AD CS. For a rebuild of an existing deployment, **reuse the securely backed-up CA**, rather than generating a new CA that invalidates existing trust. Create a new CA only for a genuinely new trust domain. In production, keep the CA separate from the application host and offline. In this lab the encrypted CA key was generated on SRV-APP01 for convenience; move its backup to secure offline storage after issuing certificates.

```bash
mkdir -p ~/iam-lab/pki
chmod 700 ~/iam-lab/pki
cd ~/iam-lab/pki
umask 077

openssl genpkey -algorithm RSA -aes-256-cbc \
  -pkeyopt rsa_keygen_bits:3072 -out barrytech-root-ca.key

openssl req -x509 -new -sha256 \
  -key barrytech-root-ca.key -days 3650 \
  -out barrytech-root-ca.crt \
  -subj "/O=BarryTech/CN=BarryTech Lab Root CA" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:0" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"

openssl x509 -in barrytech-root-ca.crt -noout -subject -issuer -dates
```

Original root validity: Dec 24, 2026 to Dec 21, 2036 UTC. Protect the CA passphrase separately. Do not copy the CA private key into Nginx, cloud portals, GitHub, or client trust stores.

Issue the leaf certificate:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out keycloak.key
openssl req -new -key keycloak.key -out keycloak.csr \
  -subj "/O=BarryTech/CN=keycloak.corp.barry-tech.com"

cat > keycloak.ext <<'EXT'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:keycloak.corp.barry-tech.com
EXT

openssl x509 -req -in keycloak.csr \
  -CA barrytech-root-ca.crt -CAkey barrytech-root-ca.key \
  -CAcreateserial -out keycloak.crt -days 365 -sha256 -extfile keycloak.ext

openssl verify -CAfile barrytech-root-ca.crt -purpose sslserver \
  -verify_hostname keycloak.corp.barry-tech.com keycloak.crt
```

Expected: `keycloak.crt: OK` (confirmed). The leaf key is unencrypted for unattended Nginx restarts; protect with restricted filesystem permissions. Record leaf expiration and renew before expiry. A TLS certificate secures HTTPS; it is not the SAML signing certificate used to establish federation trust.

### Trust the CA on the Windows testing workstation

On Ubuntu, record the SHA-256 file hash:

```bash
sha256sum ~/iam-lab/pki/barrytech-root-ca.crt
```

On **local Windows PowerShell**, not inside SSH:

```powershell
scp djogo@192.168.1.150:/home/djogo/iam-lab/pki/barrytech-root-ca.crt "$HOME\Downloads\barrytech-root-ca.crt"
Get-FileHash "$HOME\Downloads\barrytech-root-ca.crt" -Algorithm SHA256
```

Compare the hashes over a trusted channel. Only if they match:

```powershell
certutil -user -addstore Root "$HOME\Downloads\barrytech-root-ca.crt"
```

Check certmgr.msc > Current User > Trusted Root Certification Authorities > Certificates > BarryTech Lab Root CA. This only trusts the CA for that Windows user, not other VMs or devices. Do not distribute the private key. Remove this trust when no longer needed.

## 7. Configure HTTPS with host Nginx

Install Nginx on Ubuntu (not in a Docker container in the implemented design):

```bash
sudo apt install -y nginx
cd ~/iam-lab/pki
sudo mkdir -p /etc/nginx/ssl
sudo install -m 644 keycloak.crt /etc/nginx/ssl/keycloak.crt
sudo install -m 600 keycloak.key /etc/nginx/ssl/keycloak.key
sudo nano /etc/nginx/sites-available/keycloak
```

```nginx
server {
    listen 192.168.1.150:443 ssl;
    server_name keycloak.corp.barry-tech.com;

    ssl_certificate /etc/nginx/ssl/keycloak.crt;
    ssl_certificate_key /etc/nginx/ssl/keycloak.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;

        proxy_set_header Host keycloak.corp.barry-tech.com;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Host keycloak.corp.barry-tech.com;
        proxy_set_header X-Forwarded-Port 443;
        proxy_set_header X-Forwarded-Prefix "";
    }
}
```

On a fresh host, enable this site and remove the default site symlink. Do not remove unrelated sites in an existing deployment.

```bash
sudo ln -s /etc/nginx/sites-available/keycloak /etc/nginx/sites-enabled/keycloak
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

### Final Compose configuration

Edit the same Compose file in ~/iam-lab/keycloak. Keep the PostgreSQL service and volumes exactly as in Section 5. Replace the Keycloak service with the following (temporary admin credentials removed **only after verifying permanent admin access**):

```yaml
  keycloak:
    image: quay.io/keycloak/keycloak:26.8.4
    container_name: keycloak
    restart: unless-stopped
    command: start
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: ${POSTGRES_PASSWORD}
      KC_HOSTNAME: https://keycloak.corp.barry-tech.com
      KC_HTTP_ENABLED: "true"
      KC_PROXY_HEADERS: xforwarded
    ports:
      - "127.0.0.1:8080:8080"
    depends_on:
      postgres:
        condition: service_healthy
```

The final .env retains POSTGRES_PASSWORD only. Never publish it. Keycloak's start command uses production mode with TLS terminated by the host proxy; local HTTP remains enabled for the proxy hop. Proxy headers are overwritten by Nginx. The internal HTTP port remains loopback-bound.

```bash
cd ~/iam-lab/keycloak
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail=30 keycloak
```

## 8. Configure Windows split DNS

The personal Windows desktop (which hosts Hyper-V) used ISP DNS; its public resolver could not resolve the internal lab zone. Rather than changing the DNS configuration for every request or editing hosts, configure a local Windows Name Resolution Policy Table rule for this suffix.

On the personal Windows desktop, open PowerShell **as Administrator**:

```powershell
Resolve-DnsName keycloak.corp.barry-tech.com -Server 192.168.1.110
Get-DnsClientServerAddress -AddressFamily IPv4
Get-DnsClientNrptRule
Add-DnsClientNrptRule `
  -Namespace ".corp.barry-tech.com" `
  -NameServers "192.168.1.110","192.168.1.111" `
  -DisplayName "BarryTech Internal DNS"
Clear-DnsClientCache
Resolve-DnsName keycloak.corp.barry-tech.com
```

Create the rule only if no equivalent rule already exists. This machine-specific rule directs corp.barry-tech.com suffix queries to AD DNS and leaves ordinary public DNS unchanged. Domain-joined clients using AD DNS normally do not need it. If using a VPN or custom browser secure-DNS policy, check for conflicting namespace resolution. Remove only the lab rule when decommissioning it, using its exact Name from Get-DnsClientNrptRule.

Open **https://keycloak.corp.barry-tech.com** on the same Windows user profile that trusts the private CA. The permanent admin logged in successfully and the administration console displayed HTTPS URLs (confirmed visually). No SSH tunnel is required for browser access anymore.

## 9. Validation checklist and recorded evidence

| Test | Command / evidence | Result |
|---|---|---|
| Docker | sudo docker run --rm hello-world | PASS |
| PostgreSQL | docker compose ps: healthy | PASS |
| Keycloak | docker compose ps: Up, loopback 8080 | PASS |
| TLS certificate | openssl verify with server purpose and hostname | PASS: keycloak.crt: OK |
| Nginx | sudo nginx -t | PASS |
| DC01/DC02 DNS | dig against each server | PASS: 192.168.1.150 |
| Persistent Ubuntu DNS | resolvectl status ens18; getent hosts | PASS: both DCs configured |
| Local HTTPS including TLS name validation | curl -I --cacert ~/iam-lab/pki/barrytech-root-ca.crt https://keycloak.corp.barry-tech.com | PASS: HTTP 302 to HTTPS /admin/ |
| Personal Windows split DNS and browser | Keycloak admin console loaded using FQDN | PASS |
| BarryTech realm | Created, visible as barrytech-realm in master clients | PASS |
| SAML/OIDC and Grafana | Not yet implemented | Pending |

Fresh-build acceptance tests:

```bash
getent hosts keycloak.corp.barry-tech.com
sudo nginx -t
cd ~/iam-lab/keycloak
sudo docker compose ps
curl -I --cacert ~/iam-lab/pki/barrytech-root-ca.crt \
  https://keycloak.corp.barry-tech.com
```

Expected redirect: HTTP 302, Location: https://keycloak.corp.barry-tech.com/admin/. The browser should show a valid HTTPS connection and sign-in to the admin console should succeed. Reboot persistence has not been independently tested after all changes; schedule a controlled reboot and repeat validation before treating recovery as proven.

## 10. Troubleshooting reference (only if needed)

- DNS fails on Ubuntu but records exist: compare `dig @192.168.1.110 keycloak.corp.barry-tech.com +short` and `dig @192.168.1.111 ... +short` with `resolvectl status ens18`. Correct wrong nameserver values in Netplan; temporary `resolvectl dns ens18 192.168.1.110 192.168.1.111` is not persistent. Use console for changes.
- Isolate HTTPS from DNS without disabling TLS validation:

```bash
curl -I --resolve keycloak.corp.barry-tech.com:443:192.168.1.150 \
  --cacert ~/iam-lab/pki/barrytech-root-ca.crt \
  https://keycloak.corp.barry-tech.com
```

- If network changes disconnect SSH, use the server console, inspect netplan and active IP, and apply saved static settings. If necessary restore the backup and reapply; note the backup may contain the original incorrect DNS. Do not change DNS records to a DHCP address.
- If Windows resolution fails, query DC01 directly, then verify NRPT and flush client cache. Do not change all personal workstation DNS unnecessarily.
- If browser shows an untrusted certificate, verify the correct CA was imported to the same Windows user profile and certificate SAN matches the URL. Do not bypass certificate warning.
- If Nginx reports 502, check Keycloak container and logs, local port 8080 and Nginx error log. Do not publish raw Keycloak HTTP port to the LAN as a workaround.

## 11. Rebuild, backup and security boundaries

For a **new Keycloak deployment on an existing Ubuntu Server** follow sections 3–8; for **recovery of an existing realm**, restore the original PostgreSQL data, secrets and certificates instead of creating an unrelated new realm or new CA. A new realm with the same name is not the same identity environment.

Keep private backups of:
- Compose YAML, Nginx site configuration, Netplan settings and DNS record list.
- PostgreSQL database (consistent logical backup), associated configuration and credentials.
- Encrypted CA key and root certificate, CA signing passphrase stored separately, leaf certificate and private key.

Example **database backup** (recommended and not yet tested in the lab):

```bash
cd ~/iam-lab/keycloak
mkdir -p ~/iam-lab/private-backups
chmod 700 ~/iam-lab/private-backups
umask 077
sudo docker compose exec -T postgres pg_dump -U keycloak -d keycloak -Fc \
  > ~/iam-lab/private-backups/keycloak-$(date +%F).dump
```

Verify backups, keep offline/encrypted copies and test restoring to an isolated instance before relying on them. Do not store database dumps, passwords, private keys or live federation tokens in GitHub. The Compose PostgreSQL bootstrap user has broad privileges within its instance; production should separate ownership and service privileges. Before wider deployment, review restricted proxy trust addresses, reverse proxy exposure, firewall rules, SSH key authentication and MFA, secrets management, certificate renewal, log retention, backup testing and supported patch cadence. Using Keycloak's production start command alone does not make this design production-ready.

## 12. Key outcomes and next phase

- Deployed a reusable container-backed identity platform and persisted identity configuration in PostgreSQL.
- Configured private PKI, certificate issuance, trusted HTTPS and TLS termination.
- Implemented internal DNS and client split DNS without modifying the personal desktop's default resolver.
- Prepared the BarryTech realm for SAML and OIDC identity brokering.

Next: create a non-gallery Entra enterprise application, configure the Keycloak SAML broker/SP, exchange metadata and signing certificates, assign test identities and validate claims. Grafana integration, SCIM provisioning and LDAP federation are separate future exercises.

## 13. Official references

- [Docker Engine installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Keycloak container deployment](https://www.keycloak.org/getting-started/getting-started-docker)
- [Keycloak database configuration](https://www.keycloak.org/server/db)
- [Keycloak bootstrap administrator](https://www.keycloak.org/server/bootstrap-admin-recovery)
- [Keycloak hostname settings](https://www.keycloak.org/server/hostname)
- [Keycloak reverse proxy configuration](https://www.keycloak.org/server/reverseproxy)
- [PostgreSQL official container image](https://hub.docker.com/_/postgres)
- [Nginx HTTPS configuration](https://nginx.org/en/docs/http/configuring_https_servers.html)
- [OpenSSL request and certificate options](https://docs.openssl.org/master/man1/openssl-req/)
- [Netplan YAML configuration](https://netplan.readthedocs.io/en/latest/netplan-yaml/)
- [Windows NRPT rule](https://learn.microsoft.com/en-us/powershell/module/dnsclient/add-dnsclientnrptrule)
- [Windows certutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil)
