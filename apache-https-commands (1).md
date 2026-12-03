# Apache HTTPS Setup: Command Notes

All commands in the exact order they were run.

## 1] Installation and firewall

```bash
sudo apt install xca
sudo apt update
sudo apt install apache2 openssl openssh-server -y
sudo systemctl enable --now apache2
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```

## 2] Prepare the certificate files

```bash
mv server.pem server.key
chmod 700 folder
chmod 600 server.key
cat server.crt sub.crt > fullchain.crt
cd /etc/ssl
sudo mkdir gaurav
```

Go into the folder where `fullchain.crt` is, then copy:

```bash
sudo cp fullchain.crt server.key /etc/ssl/gaurav/
sudo chown root:root /etc/ssl/gaurav/server.key
```

## 3] Create the website

```bash
cd /var/www/
sudo mkdir gaurav
echo "260840123014" | sudo tee /var/www/gaurav/index.html
```

## 4] Create the virtual host

```bash
cd /etc/apache2/sites-available/
sudo vim gaurav.conf
```

Content of `gaurav.conf`:

```apache
<VirtualHost *:443>
    ServerName www.gaurav.com
    ServerAlias gaurav.com
    DocumentRoot /var/www/gaurav

    SSLEngine on
    SSLCertificateFile /etc/ssl/gaurav/fullchain.crt
    SSLCertificateKeyFile /etc/ssl/gaurav/server.key
</VirtualHost>

<VirtualHost *:80>
    ServerName www.gaurav.com
    ServerAlias gaurav.com
    Redirect permanent / https://www.gaurav.com
</VirtualHost>
```

## 5] Test and restart Apache

```bash
sudo apachectl configtest
sudo systemctl stop nginx
sudo systemctl restart httpd.service
sudo systemctl restart apache2.service
sudo systemctl status apache2.service
```

## 6] Hosts file in WSL

```bash
sudo vim /etc/hosts
```

Add this line:

```
127.0.0.1  www.gaurav.com   gaurav.com
```

## 7] Hosts file in Windows

PowerShell, run as administrator:

```powershell
notepad C:\Windows\System32\drivers\etc\hosts
```

Add this line:

```
127.0.0.1   www.gaurav.com  gaurav.com
```

## 8] WSL: trust the root certificate and enable the site

Go to the folder of the certificates, then:

```bash
sudo cp root.crt /usr/local/share/ca-certificates/root.crt

sudo update-ca-certificates
sudo a2enmod ssl
sudo a2ensite gaurav.conf
sudo systemctl reload apache2
sudo systemctl restart apache2
sudo systemctl status apache2.service
```

## 9] Copy the root certificate to Windows

Go to the folder of the certificates, then (the path can be anything):

```bash
sudo cp root.crt /mnt/c/Users/gaura/root.crt
```

## 10] Windows: import the root certificate

PowerShell (use the same path):

```powershell
certutil -addstore -f "ROOT" C:\Users\gaura\root.crt
```
