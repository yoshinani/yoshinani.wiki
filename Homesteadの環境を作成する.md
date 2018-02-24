# はじめに

- ホームディレクトリにhomestead及びyoshinaniの環境構築をすることを想定しています
    - ホームディレクトリで環境構築する場合はコマンドをコピペするだけで完成します
- ホームディレクトリ以外で環境構築を行いたい方は都度パスを読み替えて行って下さい

# 必要なツールをダウンロードする

- [Download VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Download Vagrant](https://www.vagrantup.com/downloads.html)

# Vagrantのプラグインを追加

- 起動時にhostsを自動変更してくれるプラグインを追加します

```
vagrant plugin install vagrant-hostsupdater
```

# Homestedのboxをダウンロードする

```
vagrant box add laravel/homestead
```

# Homesteadをcloneする

```
git clone https://github.com/laravel/homestead.git Homestead
```

# yoshinaniをcloneする

```
git clone https://github.com/yutanakano/yoshinani.git
```

# homestead.shを実行する

- homesteadがホームディレクトリに存在する方は以下のコマンドを実行してください

```
sh ~/yoshinani/homestead.sh
```

- homesteadがホームディレクトリに存在しない方は引数に絶対パスを入れて下さい
    - 以下は例になります

```
sh ~/yoshinani/homestead.sh /home/User/workspace/develop/homestead
```

# Homesteadを起動する

```
cd ~/Homestead
vagrant up
```

# Homestedに接続する

```
vagrant ssh
```

# Homesteadを停止する

```
vagrant halt
```

# Homesteadを破壊する

```
vagrant destroy
```

# 最後に

- ブラウザで確認する際は `yoshinani.homestead` で確認します