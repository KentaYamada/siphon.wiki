# Vagrant初回セットアップ(作成中)
### 前提条件
vagrantがインストールされていること

### セットアップ
```
cd /path/to/vagrant
vagrant init
vagrant up bento/ubuntu-16.04
vagrant ssh

sudo apt update
sudo apt -y upgrade
sudo apt install postgresql
```