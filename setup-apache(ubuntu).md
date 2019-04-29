# Install packages
```
# package update
sudo apt update
sudo apt -y ugprade

# install git
sudo apt install git

# install python3 package modules
sudo apt install -y python3-dev python3-pip
which pip3 or pip3 --version

# Install Flask
pip3 install Flask

# Check Flask & dependencies
pip3 freeze

# Install Apache & mod WSGI
sudo apt install -y apache2 libapache2-mod-wsgi-py3
```

# Setup web server
```
cd /etc/apache2/sites-available
cp -a 000-default.conf {filename}.conf
sudo vim(or else) {filename}.conf

<VirtualHost *:80>
    ServerName hogehoge
    DocumentRoot /path/to/hoge

    WSGIDaemonProcess process_name user=www-data group=www-data threads=5
    WSGIScriptAlias / /path/to/hoge/app.wsgi

    <Directory /path/to/hoge>
        WSGIProcessGroup process_name
        WSGIApplicationGroup %{GLOBAL}
        Require all granted
    </Directory>
</VirtualHost>
```

# Enable apache config
```
sudo ln -s /etc/apache/sites-available/{filename}.conf /etc/apache/sites-enabled/{filename}.conf

# disable default config
sudo unlink /etc/apache/sites-enabled/000-default.conf

# restart apache
sudo apachectrl restart
```