# Vagrant初回セットアップ
### 前提条件
vagrantがインストールされていること

### セットアップ
```
cd /path/to/vagrant
vagrant init
vagrant up bento/ubuntu-16.04
vagrant ssh
-> 接続できればOK
```

### PostgreSQLセットアップ
```
cd /vagrant/
vagrant ssh

sudo apt update
sudo apt -y upgrade
sudo apt install postgresql

インストール及びバージョン確認
psql --version

外部接続設定
cd /etc/postgresql/[version]/main
sudo vim pg_hba.conf

「IPv4 local connections:」に接続設定追加
* PostgresSQLのrootユーザーでは接続できないようにしておく
host    all             all             0.0.0.0/0               md5
host    all             postgres        0.0.0.0/0               reject
保存して終了

sudo vim postgresql.conf

以下の記入部分をコピペして内容変更
#listen_addresses = 'localhost'
-> listen_addresses = '*'
保存して終了

PostgreSQL再起動
sudo /etc/init.d/postgresql restart

Guest OSのポート開放
vim Vagrantfile
以下を追記
config.vm.network :forwarded_port, guest: 5432, host: 5432
保存して終了

(vagrant起動中であれば)再読み込み
vagrant reload
or
vagrant halt && vagrant up
```