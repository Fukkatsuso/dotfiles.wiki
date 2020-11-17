細かいコマンド等はここに書く


## UbuntuにSSH接続できるようにする
試していない．ただのメモ

サーバ側
```sh
sudo apt install openssh-server
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```
```sh
# /etc/ssh/sshd_config
Port xxxx
PasswordAuthentication no
PermitRootLogin no
```
```sh
sudo systemctl restart ssh
```

クライアント側
```sh
cd ~/.ssh
ssh-keygen -t rea -f id_rsa_xxx
scp id_rsa_xxx.pub <server-account-name>@<server-ip-address>:/home/<server-account-name>/.ssh
```
```sh
# ~/.ssh/config
Host hogehoge #ホスト名
    HostName 123.456.78.91 #IPアドレス
    User hogehoge #ログインユーザー
    IdentityFile ~/.ssh/id_rsa_xxx #秘密鍵のパス
    Port 22 #ポート番号
```

- [【Ubuntu】自宅のマシンにssh接続して開発するためのセットアップメモ](http://shimbaroid.hatenablog.jp/entry/2017/04/23/172817)
- [ubuntu 18.04 LTS のサーバーに公開鍵認証でssh接続](https://qiita.com/intel0326/items/f5d90cf1872c8338d9dd)
- [MacのTerminalで「 ssh 接続名」で SSH 接続](https://qiita.com/blendthink/items/d31e5c19751644129efc)