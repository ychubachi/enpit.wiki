# enPiT仮想環境の入手・起動方法

enPiT仮想化環境とは，演習・分散PBL時に利用する仮想Linux環境で，開発に利用する各種ツールを導入したものです．
Ruby on Rails/GitHub/TravisCI/Herokuを用いたソフトウエア開発演習に利用できます．

Vagrantで利用できるイメージファイル（box）であり，Vagrant Cloudで配布しています．
なお，vagrantコマンドのバージョンは1.5以上でなくてはなりません．

下記のコマンドで設定ファイルを生成できます．

```bash
vagrant init ychubachi/enpit
```

下記のコマンドで仮想化環境が起動します．初回既動時には，boxファイルをダウンロードするので，時間がかかります．

```bash
vagrant up
```



# 関連URL
* [Vagrant Cloud](https://vagrantcloud.com/ychubachi/boxes/enpit)