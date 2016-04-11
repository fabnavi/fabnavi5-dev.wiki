##step

1. ```$ npm install <library-name> --save```
2. ```require(<library-name>)``` in .js file
3. build
4. reload

##example
install library (e.g. redux)
```sh
vagrant@fabnavi:~/fabnavi5$ npm install redux --save
redux@3.4.0 node_modules/redux
├── loose-envify@1.1.0 (js-tokens@1.0.3)
├── lodash-es@4.9.0
└── lodash@4.9.0
vagrant@fabnavi:~/fabnavi5$
```

require it.
```js
var Redux = require('redux');
```

##そのた
 npmでinstallのときsaveオプションをつけると```package.json```に書き込まれる

> -S, --save: Package will appear in your dependencies.

[npm doc](https://docs.npmjs.com/cli/install)

```node_modules``` の中身はgitにつっこむと重いし, native扱ってることもあるので, バージョンとかだけpackage.jsonに書いておいて, ```npm install```でライブラリをインストールするのが普通。

---

```require``` すると, ```node_modules/<library>/package.json```の中のmain属性にあるファイルが読み出される 







