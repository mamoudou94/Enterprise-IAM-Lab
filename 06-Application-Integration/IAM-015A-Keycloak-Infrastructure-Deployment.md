# IAM-015A — Keycloak Infrastructure Deployment

## 1. Objective

I installed Docker Engine and Compose on an existing standalone Ubuntu application server and deployed Keycloak backed by PostgreSQL. I integrated internal AD DNS, issued a TLS certificate from a private lab CA, and configured Nginx for trusted HTTPS. The environment provides a reusable foundation for enterprise identity federation with Microsoft Entra ID.

Prerequisites: an existing Ubuntu Server with sudo and console access. AD domain join is not required.

The steps below reproduce my deployment. I ran the Linux commands on SRV-APP01 and the Windows commands on my Windows workstation. Use your own passwords, addresses and hostnames when rebuilding the lab.

## 2. Architecture

```mermaid
flowchart TD
    W["Windows lab workstation"] -->|"HTTPS 443"| N["Nginx on SRV-APP01"]
    W -.->|"Internal DNS via NRPT"| D["DC01 and DC02"]
    N -->|"HTTP via 127.0.0.1:8080"| K["Keycloak container"]
    K -->|"PostgreSQL TCP 5432 on Docker network"| P["PostgreSQL 17"]
    P --> V["Persistent named volume"]
    C["BarryTech Lab Root CA"] -.->|"Issues Keycloak server certificate"| N
    C -.->|"Root certificate trusted by Windows"| W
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

### How the components work together

| Component | Why I used it |
|---|---|
| Ubuntu Server | Hosts the application and supporting services. |
| Docker Engine | Runs Keycloak and PostgreSQL in separate containers. |
| Docker Compose | Defines both containers, their configuration, network and database volume in one YAML file. |
| Keycloak | Provides authentication, single sign-on and identity federation. |
| PostgreSQL | Stores the Keycloak configuration, realms, users and clients so the configuration survives container replacement. |
| Nginx | Receives HTTPS requests and forwards them to Keycloak on the same server. |
| Active Directory DNS | Resolves the Keycloak hostname to the Ubuntu server's IP address. |
| Private certificate authority (CA) | Issues the server certificate used by Nginx so that my Windows workstation can trust the HTTPS connection. |

When I open `https://keycloak.corp.barry-tech.com`, DNS resolves the hostname to `192.168.1.150`. Nginx receives the request over HTTPS on port 443, handles TLS encryption and forwards the request to Keycloak over HTTP at `127.0.0.1:8080`. Keycloak connects to PostgreSQL over the private Docker network.

I limited this deployment to my internal lab network. I kept the Keycloak HTTP port accessible only from the server itself and did not publish a PostgreSQL port on the host. Neither HTTPS (443) nor SSH (22) needs to be exposed to the Internet for this lab.

## 3. Persistent networking and internal DNS

I configured a static IP address on Ubuntu so that the Keycloak DNS record would continue to point to the same server after a reboot. I also configured both domain controllers as DNS servers so Ubuntu could resolve internal resources.

First, check the existing server and network configuration from the server console. Make sure the chosen IP address is available and excluded from the DHCP pool.

```bash
hostnamectl
ip -br addr
ip link show ens18
ls /etc/netplan/
timedatectl
```

| Command | Purpose |
|---|---|
| `hostnamectl` | Check the server hostname and operating system. |
| `ip -br addr` | Identify network interfaces and their IP addresses. |
| `ip link show ens18` | Check the MAC address of the interface used in my lab. |
| `ls /etc/netplan/` | Identify the existing persistent network configuration file. |
| `timedatectl` | Check system time and synchronization, which are important for certificate and token validity. |

Netplan is Ubuntu's network configuration utility. I backed up the existing YAML file, then edited it to configure the static address, gateway and DNS. Use the actual interface name, MAC address and Netplan filename on your server. Make the change from the console so a network misconfiguration does not lock you out of SSH.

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

The main settings in this file are:

- `addresses`: the static IPv4 address and subnet prefix.
- `nameservers`: DC01 and DC02 resolve internal names and forward public DNS queries.
- `search`: the internal domain suffix.
- `routes`: the default gateway used to reach other networks.
- `match` and `set-name`: identify the network interface by MAC address and name it ens18.
- `ra-overrides: use-dns: false`: prevents router advertisements from adding other IPv6 DNS servers with the networkd backend. This does not disable IPv6; check support if using another Netplan renderer or version.

Apply the configuration and verify both internal and external name resolution:

```bash
sudo netplan generate
sudo netplan apply
ip -br addr
ip route
resolvectl status ens18
getent hosts google.com
getent hosts dc01.corp.barry-tech.com
```

I created two DNS A records on DC01: **DNS Manager > Forward Lookup Zones > corp.barry-tech.com > New Host (A or AAAA)**. An A record maps a hostname to an IPv4 address:

| Record | IP | Purpose |
|---|---|---|
| srv-app01 | 192.168.1.150 | Ubuntu host |
| keycloak | 192.168.1.150 | Keycloak HTTPS virtual host |

Test DNS resolution from a Windows domain workstation. Both domain controllers should return the same Keycloak IP address:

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

The hello-world container returned a successful message, confirming Docker was working. I used sudo to manage Docker.

## 5. Deploy Keycloak and PostgreSQL

Docker Compose lets me launch both services together. Keycloak uses PostgreSQL instead of its development database so its configuration is stored in a persistent database volume.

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
3. Test the new account in a private browser window before deleting the bootstrap account. Confirm full administration access. I verified permanent administrator sign-in. Remove the temporary bootstrap account only after testing the permanent administrator.
4. Delete temporary admin after verifying permanent access; remove bootstrap variables from Compose and the temporary admin secret line from .env. Keep POSTGRES_PASSWORD.
5. Manage realms > Create realm, name barrytech, enabled On. Realm settings > General > Display name BarryTech. Keep user self-registration off; keep optional SCIM API, Organizations, UMA, fine-grained admin permissions off at this stage. At this stage I had not configured an external IdP or application client; those are covered in the subsequent federation exercises.
6. Retain Require SSL External requests during bootstrap. Once HTTPS is verified, change to All requests as a recommended hardening step, then retest (recommended hardening).

## 6. Create the private CA and Keycloak TLS certificate

### Why I created a CA

I wanted my internal Keycloak website to use trusted HTTPS. My lab did not have Active Directory Certificate Services (AD CS), and the hostname belongs to my internal DNS namespace. I used OpenSSL to create a private certificate authority called **BarryTech Lab Root CA** and issue a server certificate for Keycloak.

Public Key Infrastructure (PKI) is the system of keys, certificates, certificate authorities and trust used to establish digital identities. A certificate authority (CA) is an entity that issues and digitally signs certificates. A certificate binds an identity (such as a server hostname) to a public key. A private key is the secret part of the key pair and is used to prove ownership or create signatures.

### Understand the certificate files

| File / concept | Purpose |
|---|---|
| `barrytech-root-ca.key` | The CA's encrypted private key. I use it to sign the root certificate and issue server certificates. It must remain private. |
| `barrytech-root-ca.crt` | The self-signed root certificate containing the CA's public key. I import this into the Windows trusted root store to establish trust. |
| `keycloak.key` | Keycloak's separate server private key, used by Nginx during the TLS handshake. |
| `keycloak.csr` | Certificate Signing Request (CSR). It contains the server's public key and requested identity, signed with the server private key. It is a request, not an issued certificate. |
| `keycloak.ext` | Defines the server certificate's intended use and DNS Subject Alternative Name (SAN). |
| `keycloak.crt` | The server (leaf) certificate issued by my CA. Nginx presents it to clients connecting over HTTPS. |
| `barrytech-root-ca.srl` | Serial-number file used by OpenSSL when issuing certificates with these commands. |

### Certificate signing and trust

```mermaid
flowchart TD
    R["CA private key"] -->|"Self-signs"| C["BarryTech Root CA certificate"]
    K["Server private key"] -->|"Creates and signs request"| Q["Keycloak CSR"]
    Q --> L["Keycloak server certificate"]
    R -->|"Signs server certificate"| L
    C -->|"Import public certificate"| W["Windows trusted root store"]
    L -->|"Install with server private key"| N["Nginx"]
    N -->|"Presents server certificate over HTTPS"| W
    C -.->|"Public key verifies issuer signature"| L
```

The root certificate is self-signed because it is the starting point of my trust chain. I explicitly trust that root on my workstation. When Nginx presents the Keycloak certificate, the browser verifies that the certificate was issued by the trusted CA, matches the requested hostname, is within its validity period, and that the server possesses the corresponding private key.

In a larger PKI, a root CA normally signs intermediate CA certificates, which can then issue server certificates. I used a simpler two-level trust chain (root CA directly signs leaf certificates) for this lab; there is no intermediate CA in my configuration.

### Step 1 — Create the root CA

I generated an encrypted RSA private key and created a self-signed root certificate with a ten-year validity. The CA extensions allow it to sign certificates and certificate revocation lists; `pathlen:0` limits the chain to leaf certificates below this CA.

For an existing deployment, reuse the original securely backed-up CA rather than replacing it with a new root that clients do not trust. I created mine on SRV-APP01 for this lab; a production root CA should be separately protected and normally kept offline.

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

The output shows the issuer, subject and validity dates. The root's issuer and subject are the same because it is self-signed. Keep the CA private key and its passphrase protected and backed up separately. Only the public root certificate is distributed to clients.

### Step 2 — Create the server key and CSR, then sign the server certificate

I generated a separate RSA key pair for the Keycloak HTTPS endpoint and created a CSR. The Common Name (CN) describes the certificate subject. The Subject Alternative Name (SAN) identifies the DNS hostname that browsers check against the URL. The CA then signs the certificate with its own private key; the Keycloak private key is not used to sign the issued certificate.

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

Here, `openssl genpkey` creates the private key, `openssl req -new` creates the CSR, `openssl x509 -req` issues the certificate using the CA key, and `openssl verify` checks the issued certificate.

The verification returned `keycloak.crt: OK`. This verifies the certificate against my root CA for server authentication and the expected hostname. The leaf certificate is valid for 365 days. Renew it before expiry with the same trusted CA. I left the server private key unencrypted so Nginx can restart without a passphrase, and restricted access to the key file.

### Step 3 — Trust the CA on the Windows testing workstation

A private root CA is not automatically trusted by Windows. I imported the **public root certificate**, not the server certificate or either private key, into the Windows Current User trusted root store. This allows browsers using that store to trust certificates issued by my CA. The file hash check below confirms the transferred file matches the one on my server.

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

I verified the root certificate in **certmgr.msc > Trusted Root Certification Authorities > Certificates > BarryTech Lab Root CA**. This installs trust for my Windows user only. Other clients need to trust the same CA separately, for example through a trusted root certificate deployment policy.

### HTTPS certificate vs. SAML signing certificate

| Certificate | What it is used for | Where it is used |
|---|---|---|
| Root CA certificate | Establishes trust in certificates issued by my CA. | Windows trusted root store. |
| Keycloak TLS certificate | Identifies the HTTPS server and enables authenticated, encrypted communication. | Nginx, together with the server private key. |
| Entra SAML signing certificate | Provides the public key Keycloak uses to verify that a SAML response/assertion was signed by the trusted Entra identity provider and was not modified. | Entra enterprise application SAML configuration and Keycloak identity provider configuration. |

These are independent trust relationships. My CA signs the HTTPS server certificate. In the SAML integration, Entra signs SAML messages using its own signing private key, and Keycloak validates the signatures using the corresponding public signing certificate. The SAML signing certificate does not establish browser HTTPS trust. See IAM-015B for the federation configuration.

## 7. Configure HTTPS with host Nginx

I installed Nginx directly on Ubuntu as a reverse proxy. It listens for HTTPS requests on port 443 using the Keycloak server certificate and private key. Nginx decrypts the incoming TLS traffic and forwards the HTTP request to Keycloak on localhost. This is called **TLS termination**. The forwarded headers let Keycloak know that the original browser request used HTTPS and the public-facing hostname (internal to my lab).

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

The final .env retains POSTGRES_PASSWORD only. I switched Keycloak from development mode (start-dev) to production mode (start). Nginx handles HTTPS, so Keycloak keeps HTTP enabled for the local proxy connection only. The hostname and forwarded headers ensure that Keycloak generates the correct HTTPS links.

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

## 9. Validation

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

Fresh-build acceptance tests:

```bash
getent hosts keycloak.corp.barry-tech.com
sudo nginx -t
cd ~/iam-lab/keycloak
sudo docker compose ps
curl -I --cacert ~/iam-lab/pki/barrytech-root-ca.crt \
  https://keycloak.corp.barry-tech.com
```

Expected redirect: HTTP 302, Location: https://keycloak.corp.barry-tech.com/admin/. The browser should show a valid HTTPS connection and sign-in to the admin console should succeed. To verify reboot persistence, schedule a controlled reboot and repeat these checks.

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

## 12. Key outcomes

- Deployed a reusable container-backed identity platform and persisted identity configuration in PostgreSQL.
- Configured private PKI, certificate issuance, trusted HTTPS and TLS termination.
- Implemented internal DNS and client split DNS without modifying the personal desktop's default resolver.
- Prepared the BarryTech realm for SAML and OIDC identity brokering.

Continue to [IAM-015B](IAM-015B-SAML-Federation-Entra-ID-Keycloak.md) for the implemented SAML integration.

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
- [OpenSSL certificate issuance and signing](https://docs.openssl.org/master/man1/openssl-x509/)
- [Microsoft Entra SAML token signing](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/certificate-signing-options)
- [Netplan YAML configuration](https://netplan.readthedocs.io/en/latest/netplan-yaml/)
- [Windows NRPT rule](https://learn.microsoft.com/en-us/powershell/module/dnsclient/add-dnsclientnrptrule)
- [Windows certutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil)
