# SD カードを作る

このパートの流れ

- 公式の書き込みソフトでイメージを書き込む
- 有線 LAN 経由で ssh できるようにする

## 公式の書き込みソフトでイメージを書き込む

- 公式サイトから Imager をダウンロード
  - https://www.raspberrypi.org/downloads/
- 手順にしたがって Lite 版を書き込む

## 有線 LAN 経由で ssh できるようにする

- SSD カードの`/boot`ディレクトリに`ssh`という空のファイルを作成する

# 初期設定

このパートの流れ

- 有線 LAN で ssh 接続する
- raspi-config 等の初期設定をする
- ユーザー名を変更する
- Linux ユーザーと bash 周りの設定をする

## 有線 LAN で ssh 接続する

- raspberrypi.local がすでに使われてないことを確認
- 有線 LAN に接続し、電源をつなぐ

```
# Macから実行

ssh pi@raspberrypi.local
```

## raspi-config 等の初期設定をする

```
# 起動時はコンソールで起動
sudo raspi-config nonint do_boot_behaviour B1

# もろもろ有効化
sudo raspi-config nonint do_camera 0
sudo raspi-config nonint do_i2c 0
sudo raspi-config nonint do_spi 0
sudo raspi-config nonint do_serial 0

# GPUへのメモリ割り当て量を設定
# カメラを使わなければ16などでもOK
sudo raspi-config nonint do_memory_split 256

# 再起動する
sudo shutdown -r now
```

ロケールを設定する

```
sudo perl -pe 's/^# (ja_JP.UTF-8 UTF-8)/$1/g' -i /etc/locale.gen
sudo perl -pe 's/^# (en_US.UTF-8 UTF-8)/$1/g' -i /etc/locale.gen
sudo locale-gen
sudo update-locale LANG=en_US.UTF-8
sudo raspi-config nonint do_change_timezone Asia/Tokyo
```

## ユーザー名を変更する

使用したいユーザー名をセット

pi ユーザーでログインしたまま pi ユーザーの変更はできないため、一時作業用の仮ユーザーを作成する

```
# tmpユーザーの作成
sudo useradd -M tmp
sudo gpasswd -a tmp sudo
sudo passwd tmp

# ログアウト
exit
```

tmp ユーザーでログインし、pi ユーザーを任意のユーザー名に変更する

```
# tmpユーザーでログイン
ssh tmp@raspberrypi.local

# ユーザー名をセット
username={ユーザー名}

# piユーザーのリソースを任意のユーザーに変更
sudo usermod -l ${username} pi
sudo usermod -d /home/${username} -m ${username}
sudo groupmod -n ${username} pi

# ログアウト
exit
```

変更後のユーザーでログインし、一時作業用のユーザーを削除する

```
# 新しいユーザー名でログイン（パスワードはまだraspberryのまま）
ssh {ユーザー名}@raspberrypi.local

# tmpユーザーの削除
sudo userdel tmp
```

## Linux ユーザーと bash 周りの設定をする

```
# パスワードの変更
sudo passwd ${username}

# パスワード無しでsudoできるようにする
sudo visudo

# 以下を追加
# ${username} ALL=(ALL) NOPASSWD: ALL
# Ctrl + O で保存
# file名から「.tmp」を消してEnter
# Ctrl + X
```

最低限の bash の設定とアプリケーションのインストールをしておく

```
# bashの設定
cat << EOF | sudo tee -a ~/.bash_aliases
alias ll='ls -l'
alias la='ls -la'
EOF
source .bash_aliases

# アプリケーションのインストール
sudo apt update && sudo apt install -y git vim fonts-noto
```
