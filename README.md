# Private PKI + HTTPS Website (OpenSSL, BIND9, Apache)

Chain of trust:

```
rootCA11 (self-signed, trusted by Windows)
   └── subCA11 (signed by root)
          └── www.boomshakalaka.in (signed by subCA, used by Apache)
```

**Your values** (change if different):

| Item | Value |
|------|-------|
| Ubuntu user | `sarfaraz` |
| Server IP | `192.168.1.11` (check: `hostname -I`) |
| Domain | `www.boomshakalaka.in` |
| Work folder | `~/pKI` |

Do the steps **in order**. After each step, run the check command before moving on.

---

## Step 1: Folder structure

```bash
mkdir -p ~/pKI/{rootca,subca,web}
for d in rootca subca web; do mkdir -p ~/pKI/$d/{certs,csr,private}; done
ls ~/pKI/*
```

Why: `certs` = certificates, `csr` = signing requests, `private` = private keys. One set per authority avoids mixing keys.

Check: each of the three folders contains `certs csr private`.

---

## Step 2: Root CA

```bash
cd ~/pKI/rootca
openssl genrsa -out private/rootCA11.key 2048
openssl req -x509 -new -nodes -key private/rootCA11.key -sha256 -days 3650 -out certs/rootCA11.crt
```

Prompts (use these):

```
Country Name:        IN
State:               MH
Locality:            Pune
Organization:        CDAC
Organizational Unit: ACTS
Common Name:         rootCA11
Email:               <your email>
```

Why: the root has no parent, so it is self-signed (`-x509`). `-nodes` = no key passphrase (lab only). The CN must differ for every certificate.

Check:
```bash
ls certs/ private/
openssl x509 -in certs/rootCA11.crt -noout -subject -dates
```

---

## Step 3: Sub CA

### 3a. Key and CSR

```bash
cd ~/pKI/subca
openssl genrsa -out private/subCA11.key 2048
openssl req -new -key private/subCA11.key -out csr/subCA11.csr
```

Same prompts as above, but **Common Name: `subCA11`**. At the "extra attributes" prompt, press Enter to skip (or enter anything, it is not used).

### 3b. Extension file

```bash
cat > subca_ext.cnf << 'EOF'
basicConstraints=critical,CA:TRUE,pathlen:0
keyUsage=critical,keyCertSign,cRLSign
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
EOF
ls
```

Why: `CA:TRUE` allows signing certificates. `pathlen:0` = it can sign websites but not create more CAs.

### 3c. Sign with the root

```bash
openssl x509 -req -in csr/subCA11.csr \
  -CA ../rootca/certs/rootCA11.crt -CAkey ../rootca/private/rootCA11.key \
  -CAcreateserial -out certs/subCA11.crt -days 1825 -sha256 -extfile subca_ext.cnf
```

Check: output says `Certificate request self-signature ok`, and `ls certs/` shows `subCA11.crt`.

---

## Step 4: Website certificate

### 4a. Key and CSR

```bash
cd ~/pKI/web
openssl genrsa -out private/boomshakalaka.key 2048
openssl req -new -key private/boomshakalaka.key -out csr/boomshakalaka.csr
```

**Common Name must be `www.boomshakalaka.in`.**

### 4b. Extension file (with SAN)

```bash
cat > server_ext.cnf << 'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,nonRepudiation,keyEncipherment,keyAgreement
extendedKeyUsage=serverAuth,clientAuth,emailProtection
subjectAltName=@alt_names

[alt_names]
DNS.1=www.boomshakalaka.in
EOF
```

Why: browsers check `subjectAltName`, not the CN. Without it you get a name-mismatch error.

### 4c. Sign with the Sub CA

```bash
openssl x509 -req -in csr/boomshakalaka.csr \
  -CA ../subca/certs/subCA11.crt -CAkey ../subca/private/subCA11.key \
  -CAcreateserial -out certs/boomshakalaka.crt -days 365 -sha256 -extfile server_ext.cnf
```

### 4d. Full chain

```bash
cat certs/boomshakalaka.crt ../subca/certs/subCA11.crt ../rootca/certs/rootCA11.crt > certs/fullchain.crt
```

Why: the server sends site cert + Sub CA (+ root) so the browser can build the chain. Order: site, sub CA, root.

Check:
```bash
ls certs/
openssl verify -CAfile ../rootca/certs/rootCA11.crt -untrusted ../subca/certs/subCA11.crt certs/boomshakalaka.crt
```
Expected: `certs/boomshakalaka.crt: OK`

---

## Step 5: DNS (BIND9)

### 5a. Install

```bash
sudo apt update && sudo apt install -y bind9 dnsutils
```

### 5b. Declare the zone

```bash
sudo nano /etc/bind/named.conf.local
```

Add:

```
zone "boomshakalaka.in" {
    type master;
    file "/etc/bind/db.boomshakalaka.local";
};
```

### 5c. Zone file

```bash
sudo cp /etc/bind/db.local /etc/bind/db.boomshakalaka.local
sudo tee /etc/bind/db.boomshakalaka.local > /dev/null << 'EOF'
$TTL    604800
@   IN  SOA boomshakalaka.in. root.boomshakalaka.in. (
            3        ; Serial
            604800   ; Refresh
            86400    ; Retry
            2419200  ; Expire
            604800 ) ; Negative Cache TTL
;
@    IN  NS   ns.boomshakalaka.in.
@    IN  A    192.168.1.11
ns   IN  A    192.168.1.11
www  IN  A    192.168.1.11
EOF
```

Why: maps names to your server IP. The `www` record is required for `www.boomshakalaka.in`. Increase the Serial every time you edit this file.

### 5d. Options file

```bash
sudo nano /etc/bind/named.conf.options
```

Content:

```
options {
        directory "/var/cache/bind";
        forwarders { 8.8.8.8; };
        dnssec-validation auto;
        listen-on-v6 { any; };
};
```

nano keys: `Ctrl+O`, `Enter` (save), `Ctrl+X` (exit). Quit without saving: `Ctrl+X`, then `N`.

### 5e. Validate and restart

```bash
sudo named-checkconf
sudo named-checkzone boomshakalaka.in /etc/bind/db.boomshakalaka.local
sudo systemctl restart bind9
dig @127.0.0.1 www.boomshakalaka.in +short
```

Expected: `192.168.1.11`

---

## Step 6: Apache HTTPS

### 6a. Install Apache and test page

```bash
sudo apt install -y apache2
echo "<h1>Welcome to boomshakalaka.in</h1>" | sudo tee /var/www/html/index.html
```

### 6b. Copy certificate files

```bash
mkdir -p ~/certs
cp ~/pKI/rootca/certs/rootCA11.crt ~/pKI/web/certs/fullchain.crt ~/pKI/web/private/boomshakalaka.key ~/certs/
ls -l ~/certs
```

Check: three files listed.

### 6c. Virtual host

```bash
sudo tee /etc/apache2/sites-available/boomshakalaka-ssl.conf > /dev/null << 'EOF'
<VirtualHost *:443>
    ServerName www.boomshakalaka.in
    ServerAlias boomshakalaka.in
    DocumentRoot /var/www/html

    SSLEngine on
    SSLCertificateFile    /home/sarfaraz/certs/fullchain.crt
    SSLCertificateKeyFile /home/sarfaraz/certs/boomshakalaka.key
</VirtualHost>
EOF
```

Why: port 443 = HTTPS. The cert file is the full chain; the key file is the private key of the site certificate.

### 6d. Enable and restart

```bash
sudo a2enmod ssl
sudo a2ensite boomshakalaka-ssl
sudo apache2ctl configtest
sudo systemctl restart apache2
sudo systemctl status apache2 --no-pager
```

Expected: `Syntax OK` and `active (running)`.

### 6e. If Apache cannot read the files, use /etc/ssl

```bash
sudo mkdir -p /etc/ssl/boomshakalaka
sudo cp ~/certs/fullchain.crt ~/certs/boomshakalaka.key /etc/ssl/boomshakalaka/
sudo chmod 600 /etc/ssl/boomshakalaka/boomshakalaka.key
sudo sed -i 's#/home/sarfaraz/certs/#/etc/ssl/boomshakalaka/#g' /etc/apache2/sites-available/boomshakalaka-ssl.conf
sudo apache2ctl configtest && sudo systemctl restart apache2
```

### 6f. Local test on Ubuntu

```bash
curl -v --cacert ~/certs/rootCA11.crt --resolve www.boomshakalaka.in:443:127.0.0.1 https://www.boomshakalaka.in
```

Expected: `SSL certificate verify ok` and the welcome page.

---

## Step 7: Windows 11 client

### 7a. Copy `rootCA11.crt` to Windows

Use WinSCP: protocol SFTP, host `192.168.1.11`, port `22`, user `sarfaraz`. Download `/home/sarfaraz/certs/rootCA11.crt`.

Or from Windows PowerShell:

```powershell
scp sarfaraz@192.168.1.11:/home/sarfaraz/certs/rootCA11.crt .
```

### 7b. Trust the root

1. `Win+R`, run `certmgr.msc`
2. Right-click **Trusted Root Certification Authorities** → **All Tasks** → **Import**
3. Select `rootCA11.crt`, store: **Trusted Root Certification Authorities**
4. Accept the security warning

Why: Windows then trusts everything chained to your root. Never copy or import any `.key` file.

### 7c. Hosts file

1. Open Notepad **as Administrator**
2. File → Open → `C:\Windows\System32\drivers\etc\hosts` (set filter to **All Files**)
3. Add at the end and save:

```
192.168.1.11   www.boomshakalaka.in
```

Check from Windows:
```
ping 192.168.1.11
ping www.boomshakalaka.in
```

---

## Step 8: Final test

Restart the browser, open `https://www.boomshakalaka.in`.
Expected: padlock and "Welcome to boomshakalaka.in".

Server-side verification:

```bash
openssl s_client -connect www.boomshakalaka.in:443 -CAfile ~/certs/rootCA11.crt </dev/null | grep -E "Verify return|subject|issuer"
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Can't open "subca_ext.cnf"` | Create the file in the folder you run the command from (Step 3b) |
| `SSLCertificateFile ... does not exist` | Wrong username in path. Use `/home/sarfaraz/...` and re-run Step 6b |
| Name mismatch in browser | SAN missing (Step 4b) or URL is not `www.boomshakalaka.in`. Re-issue the cert |
| "Not secure" / untrusted | Root not in Trusted Root store; restart browser |
| Site not reachable from Windows | Wrong IP (use `hostname -I`, not Docker `172.x` IPs); check `ping`; `sudo ufw allow 443` if firewall is on |
| Apache fails to start | `sudo apache2ctl configtest`; check cert/key paths and that the key matches the cert |
| Key and cert mismatch check | `openssl x509 -noout -modulus -in ~/pKI/web/certs/boomshakalaka.crt \| md5sum` and `openssl rsa -noout -modulus -in ~/pKI/web/private/boomshakalaka.key \| md5sum` must match |
| DNS returns nothing | Run `named-checkzone`; confirm the `www` record; restart bind9 |
| Changed the IP | Edit zone file, increase Serial, restart bind9, update Windows hosts file |
