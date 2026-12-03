# Apache HTTPS Setup with a Private CA (Ubuntu on WSL)

Host a website over HTTPS using Apache2 on Ubuntu (WSL), with certificates issued by a private Certificate Authority created in **XCA**. The site is served at `https://www.gaurav.com` and is trusted by both WSL (`curl`) and the Windows browser.

## Overview

| Item | Value |
|------|-------|
| OS | Ubuntu (WSL on Windows) |
| Web server | Apache2 |
| Domain | `www.gaurav.com`, `gaurav.com` |
| Web root | `/var/www/gaurav` |
| Certificate store | `/etc/ssl/gaurav/` |
| Virtual host file | `/etc/apache2/sites-available/gaurav.conf` |
| CA tool | XCA |

## Certificate files used

| File | Purpose |
|------|---------|
| `root.crt` | Root CA certificate (must be trusted by clients) |
| `sub.crt` | Intermediate (sub) CA certificate |
| `server.crt` | Server certificate for `www.gaurav.com` |
| `server.pem` → `server.key` | Server private key (renamed) |
| `fullchain.crt` | `server.crt` + `sub.crt` combined |

> **Note:** When creating the server certificate in XCA, add both `www.gaurav.com` and `gaurav.com` under **Subject Alternative Name (SAN)**. Without SAN, Chrome and Edge show a warning even if the CA is trusted.

---

## 1. Install packages

```bash
sudo apt update
sudo apt install xca apache2 openssl openssh-server -y
sudo systemctl enable --now apache2
sudo systemctl enable --now ssh
```

## 2. Configure the firewall (firewalld)

```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

## 3. Prepare the certificate files

Go to the folder containing the exported certificates and key.

```bash
# Rename the private key and restrict its permissions
mv server.pem server.key
chmod 600 server.key

# Build the full chain (server certificate first, then intermediate)
cat server.crt sub.crt > fullchain.crt
```

## 4. Copy the files to the system store

```bash
sudo mkdir -p /etc/ssl/gaurav
sudo cp fullchain.crt server.key /etc/ssl/gaurav/
sudo chown root:root /etc/ssl/gaurav/server.key
sudo chmod 600 /etc/ssl/gaurav/server.key
```

## 5. Create the website

```bash
sudo mkdir -p /var/www/gaurav
echo "260840123014" | sudo tee /var/www/gaurav/index.html
```

## 6. Create the virtual host

```bash
sudo vim /etc/apache2/sites-available/gaurav.conf
```

Paste the following (plain text only, no Markdown links):

```apache
<VirtualHost *:443>
    ServerName www.gaurav.com
    ServerAlias gaurav.com
    DocumentRoot /var/www/gaurav

    SSLEngine on
    SSLCertificateFile    /etc/ssl/gaurav/fullchain.crt
    SSLCertificateKeyFile /etc/ssl/gaurav/server.key
</VirtualHost>

<VirtualHost *:80>
    ServerName www.gaurav.com
    ServerAlias gaurav.com
    Redirect permanent / https://www.gaurav.com/
</VirtualHost>
```

## 7. Enable SSL and the site

```bash
sudo a2enmod ssl
sudo a2ensite gaurav.conf
sudo apachectl configtest        # expect: Syntax OK
sudo systemctl restart apache2
sudo systemctl status apache2 --no-pager
```

## 8. Map the domain to localhost

**In WSL** (`/etc/hosts`):

```bash
sudo vim /etc/hosts
```

```
127.0.0.1   www.gaurav.com   gaurav.com
```

**In Windows** (PowerShell as Administrator):

```powershell
notepad C:\Windows\System32\drivers\etc\hosts
```

```
127.0.0.1   www.gaurav.com   gaurav.com
```

Then flush the DNS cache:

```powershell
ipconfig /flushdns
```

## 9. Trust the Root CA

### In WSL (for `curl`)

Go to the folder containing `root.crt`:

```bash
sudo cp root.crt /usr/local/share/ca-certificates/root.crt
sudo update-ca-certificates
```

### In Windows (for Chrome / Edge)

Copy the certificate to a Windows path from WSL:

```bash
sudo cp root.crt /mnt/c/Users/gaura/root.crt
```

Import it into the Windows Trusted Root store (PowerShell as Administrator, use the same path):

```powershell
certutil -addstore -f "ROOT" C:\Users\gaura\root.crt
```

> **Firefox** uses its own certificate store. Import `root.crt` there separately: *Settings → Privacy & Security → Certificates → View Certificates → Authorities → Import*.

Close and reopen the browser after importing.

## 10. Verify

```bash
curl https://www.gaurav.com
curl -v https://www.gaurav.com
sudo ss -tlnp | grep -E ':80|:443'
sudo openssl x509 -in /etc/ssl/gaurav/fullchain.crt -noout -subject -issuer -dates
```

Expected output of the first command:

```
260840123014
```

In the browser, open `https://www.gaurav.com`. The padlock should show a valid certificate.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `systemctl reload` says "Interactive authentication required" | Run with `sudo` |
| `</VirtualHost> without matching <VirtualHost>` | Opening tag is missing or malformed in `gaurav.conf`; check for stray Markdown like `[www.gaurav.com](...)` |
| `apache2.conf` error on line 225 | That line only includes `sites-enabled/*.conf`; the real error is in the site file named in the message. Run `sudo apache2ctl configtest` |
| `curl` works but browser does not | Windows hosts file entry or Windows trust store import is missing |
| Browser shows certificate warning | Root CA not imported into the browser's trust store, or SAN missing in the certificate |
| `ERR_CONNECTION_REFUSED` | Apache is not running or SSL module/site not enabled |
| `ERR_NAME_NOT_RESOLVED` | Windows hosts entry missing; run `ipconfig /flushdns` |

## Useful commands

```bash
sudo systemctl status apache2 --no-pager     # service status
sudo apache2ctl configtest                   # syntax check
sudo journalctl -xeu apache2.service         # service logs
sudo tail -f /var/log/apache2/error.log      # Apache error log
sudo a2dissite gaurav.conf                   # disable site
```
