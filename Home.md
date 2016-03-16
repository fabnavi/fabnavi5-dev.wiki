Welcome to the fabnavi5-dev wiki!

# fabnavi5-dev
* [Fabnavi Setup](https://github.com/fabnavi/fabnavi5-dev/wiki#setup)
* [Browse](https://github.com/fabnavi/fabnavi5-dev/wiki#browse)
* [Directory Structure](https://github.com/fabnavi/fabnavi5-dev/wiki#directory-structure)

##Directory Structure

* VirtualMachine ( vagrant ssh するとここに入れる )
```
/home/vagrant 
 ├── install.sh
 └── fabnavi5 <-- localのdataディレクトリがvagrant内では, このディレクトリになってる(Synced Dir)
      ├── Gemfile
      ├── Gemfile.lock
      ├── Guardfile
      ├── README.rdoc
      ├── Rakefile
      ├── (node_modules) 
 
```

* LocalMachine
```
(your workspace)
 ├ fabnavi5-dev
   ├── README.md
   ├── Vagrantfile
   ├── chef-repo
   └── data <== ("vagrant up" するのに必要)
       ├── Gemfile
       ├── Gemfile.lock
       ├── Guardfile
       ├── README.rdoc
       ├── Rakefile
```

##setup
下記のものをインストールしてください。

* VirtualBox：VirtualBox 4.3.26
* Vagrant：Vagrant 1.7.4
* Chef：Chef Development Kit Version: 0.4.0

Vagrantをインストールしたら、以下のコマンドを実行してください。
```sh
$ vagrant plugin install vagrant-omnibus
$ vagrant plugin install vagrant-chef-zero
$ vagrant plugin install vagrant-vbox-snapshot
```

このリポジトリを clone して、`vagrant up` を実行してください。
```sh
$ git clone git@github.com:fabnavi/fabnavi5-dev.git
$ cd fabnavi5-dev
$ mkdir data
$ vagrant up
```

fabnavi5 をリポジトリからダウンロードしてください。
```sh
$ cd data/
$ git clone git@github.com:fabnavi/fabnavi5.git .
```

fabnavi5 をセットアップしてください。
```sh
$ vagrant ssh
$ cd fabnavi5
$ bundle install
$ npm install
$ bundle exec rake db:create
$ bundle exec rake db:migrate
$ npm run build
```

##browse

Vagrantを起動して, Railsとgulpを立ち上げます
```sh
$ vagrant up (初回のみ)
$ vagrant ssh
$ cd fabnavi5
$ bundle exec rails s -b 0.0.0.0

```

FirefoxなどのWebプラウザを立ち上げて
``` http://192.168.33.10:3000 ```
にアクセスしてください


##fabnavを最新状態にするには

fabnavi5-dev(開発環境の更新)
```sh
$ cd fabnavi-dev
$ git pull origin master
$ vagrant up
$ vagrant provision
```

fabnavi5 (ローカルマシンから本体の更新)
```sh
$ cd data
$ git pull origin master
$ vagrant up
$ vagrant ssh
$ cd fabnavi5
$ bundle install
$ bundle exec rake db:migrate 
$ npm instal
$ npm run build
```
もし ```bundle exec rake db:migrate``` うまくいかなかったら, データベースを消してもっかいつくってみる
```sh
bundle exec rake db:drop
bundle exec rake db:setup
```

##js開発時
```sh
$ vagrant up
$ vagrant ssh
$ cd fabnavi5
$ tmux 
$ bundle exec guard
$ C-a c
$ npm start
$ bundle exec rails s -b 0.0.0.0
```
別途ブラウザにlivereload addonを入れてください