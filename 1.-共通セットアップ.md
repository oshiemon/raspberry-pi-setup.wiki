# SD カードを作る

## 公式の書き込みソフトでイメージを書き込む

- 公式サイトから Imager をダウンロード
  - https://www.raspberrypi.org/downloads/
- 手順にしたがって Lite 版を書き込む

## 有線 LAN 経由で ssh できるようにする

- SSD カードの`/boot`ディレクトリに`ssh`という空のファイルを作成する

# 初期設定

## 有線 LAN で ssh 接続する

- raspberrypi.local がすでに使われてないことを確認
- 有線 LAN に接続し、電源をつなぐ

```
# Macから実行（最初のデフォルトパスワードはraspberry）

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
# パスワードの入力を求められるが、一時的に使うだけなので何でもよい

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
```

## 最低限のアプリケーションをインストールする

```
sudo apt update
sudo apt upgrade
sudo apt install -y git vim fonts-noto
```

## WIFIを設定する

```
# 設定ファイルを書き込む
SSID={SSIDの名前}
PASS={パスワード}
sudo raspi-config nonint do_wifi_country JP
sudo sh -c "wpa_passphrase ${SSID} ${PASS} | grep -v '#psk=' >> /etc/wpa_supplicant/wpa_supplicant.conf"

# 再起動
sudo shutdown -r now
```

```
# ログインしなおす
ssh {ユーザー名}@raspberrypi.local

# WIFIの設定を確認する
ifconfig

# wlan0のIPアドレスを確認し、別のターミナルを開いて入ってみる
ssh {ユーザー名}@${wlan0のIPアドレス}

# 接続できたら一度シャットダウン
sudo shutdown -h now

# 停止したら、有線を抜いて手動で再起動し、無線でログインする
ssh {ユーザー名}@${wlan0のIPアドレス}

# MACアドレスを確認する
ifconfig
```

## ルーターでローカルIPアドレスを固定する

- 先ほど確認したMACアドレスを使用して設定する
- 設定したアドレスはメモしておく

## ホスト名を変更し、鍵認証で接続できるようにする

```
# ホスト名を設定
sudo raspi-config nonint do_hostname {ホスト名}

# 再起動
sudo shutdown -r now
```

```
# 新ホスト名でログイン
ssh oshiemon@{ホスト名}.local

# .sshディレクトリを作成
mkdir .ssh && chmod 700 .ssh
```

```
# 別のターミナルを開いて、Macから公開鍵を送る
cat ~/.ssh/id_rsa.pub | ssh {ユーザー名}@{ホスト名}.local 'cat >> .ssh/authorized_keys'

# 念のためもろもろリセット
sudo rm -v /etc/ssh/ssh_host*
sudo dpkg-reconfigure openssh-server

# sshをリロード
sudo service ssh reload

# ログアウト
exit
```

Macの.ssh/configに以下を追記する

```
Host {ホスト名}
  User ユーザー名
  Hostname {メモしておいた固定のローカルIPアドレス}
  IdentityFile ~/.ssh/id_rsa
```

sshでつながることを確認する

```
ssh {ホスト名}
```

パスワードではログインできないようにする

```
sudo vim /etc/ssh/sshd_config
```

以下を変更する

```
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM no
```

```
# sshをリロードする
sudo service ssh reload
```

別ターミナルを開いて、念のため引き続き鍵認証でログインできることを確認する
```
ssh {ホスト名}
```
