# 必要なツールをダウンロードする

- [Download VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Download Vagrant](https://www.vagrantup.com/downloads.html)

# Vagrantのプラグインを追加

- 起動時にhostsを自動変更してくれるプラグインを追加します

```
vagrant plugin install vagrant-hostsupdater
```

# Homestedのboxをダウンロードする

- パスは都度置き換えて下さい

```
vagrant box add laravel/homestead
```

# Homesteadをcloneする

```
git clone https://github.com/laravel/homestead.git Homestead
```

# yoshinaniをcloneする

- パスは都度置き換えて下さい

```
git clone https://github.com/yutanakano/yoshinani.git
```

# Homestead.yamlをコピーする

- パスは都度置き換えて下さい

```
cp ~/yoshinani/setup/homestead.d/Homestead.yaml ~/Homestead
```

- ホームディレクトリ配下以外に設置した場合は都度置き換えて下さい
    - 以下のファイルを編集する
    - `~/Homestead/Homestead.yaml`

```
ip: 192.168.10.10
memory: 2048
cpus: 1
provider: virtualbox
authorize: ~/.ssh/id_rsa.pub
keys:
    - ~/.ssh/id_rsa
folders:
    -
        map: ~/yoshinani # 自分の環境に合わせる
        to: /home/vagrant/code
sites:
    -
        map: yoshinani.dev
        to: /home/vagrant/code/public
databases:
    - homestead
name: code
hostname: code
```

# hostsにyoshinaniを登録する

- パスは都度置き換えて下さい

- 以下コマンドで `hosts` の末尾に下記を登録する
    - `sudo vim /etc/hosts`

```
192.168.10.10 yoshinani.dev
```

# Homesteadを起動する

- パスは都度置き換えて下さい

```
cd ~/Homestead
vagrant up
```

# Homestedに接続する

```
vagrant ssh
```

# 最後に

- ブラウザで確認する際は `yoshinani.dev` で確認します