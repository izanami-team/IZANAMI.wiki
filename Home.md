# 利用方法

IZANAMIのAnsible Playbookでは以下のことが行えます

1. サーバの初期設定
   * localeからsshなどの初期設定
   * swapやリポジトリの設定
   * セキュリティなどの設定
2. WEBサーバの構築
   * ApacheやPHPなどを設定します
3. CMSサーバの構築
   * Movable Type・MySQLなどを設定します
4. WEB/CMSサーバの構築
   * WEB/CMSサーバの全てを設定します

## 対象サーバ

基本的にSSHでアクセスできる環境であれば問題なく動作するとは思いますが
確認が取れている環境は以下になります

1. Vagrantでのローカルテスト環境のサーバ構築
2. AWS・GCP・さくらなどのVPSやクラウド環境のサーバ構築

## 利用方法

1. さくらのVPSでの構築サンプル
   * https://colsis.jp/blog/tech/sakura-vps-movable-type-ansible.html
2. サーバ毎のymlのサンプル
   * https://gist.github.com/onagatani/f75638904ac0cc6b5eba95cf4e0bab5c
