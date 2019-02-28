# フロントエンド環境構築(作成中)
### 構成
- CSS
    - Sass
    - Bulma
    - Fontawesome5
- JavaScript
    - Vue
    - Buefy
    - axios
    - lodash

### 事前準備
node/npmがインストールされていること(nodebrewなどのnodeバージョン管理推奨)

### セットアップ
```
# install vue cli
npm install -g @vue/cli-init@3.0.1

# initialize project
vue init webpack project_dir
cd project_dir

# install sass
npm install --save-dev node-sass sass-loader

# install extend packages
npm install --save buefy @fortawesome/fontawesome-free

# install http client package
npm install --save axios
```

### ライブラリ読み込み
```
main.js

import Vue from "vue";
import Buefy from "buefy";
import App from './App';
import router from './router';
import "@fortawesome/fontawesome-free/css/all.css";
import "@fortawesome/fontawesome-free/css/fontawesome.css";

// import buefy and set default icon "fontawesome"
Vue.use(Buefy, {
    defaultIconPack: 'fas'
});
```