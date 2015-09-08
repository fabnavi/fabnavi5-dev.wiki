#Style and View

##現状
* Sass
* [Bourbon](http://bourbon.io/)
* [Neat](http://neat.bourbon.io/)
* [Jade](http://jade-lang.com/)
* ```app/assets/stylesheets/application```
* app/assets/javascripts/client/templates/*.jade

まずアクセスすると```app/views/layouts/application.erb```の﻿```stylesheet_link_tag```によって```application.css```が呼び出されます。
```application.css```はマニフェストファイルという奴で, いろいろいい感じにやってくれます。仕組みは[こちら](http://qiita.com/samurairunner/items/da22eddb64e867b4e145)をみると分かりやすいかと思います。

##つまり
* ```app/assets/stylesheets/*```
* ```app/assets/javascripts/client/templates/*.jade```

を編集することで見た目を変えることができます。