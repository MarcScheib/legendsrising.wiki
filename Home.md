# Welcome to the legendsrising wiki!

## vhost config

Add this to your **httpd-vhosts.conf**. In addition, uncomment **NameVirtualHost *:80**.
```
<VirtualHost *:80>
    DocumentRoot "C:\Users\USER\IntelliJ Projects\legendsrising\public"
    ServerName lr.local
    ServerAlias www.lr.local
    <Directory "C:\Users\USER\IntelliJ Projects\legendsrising\public">
            Order allow,deny
            Allow from all
            Require all granted
            AllowOverride All
    </Directory>
</VirtualHost>
```