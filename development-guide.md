# 開発ガイド
## Issueの作成ルール
※ 事前にマイルストーンを設定する
1. Issueを作成する
2. ラベルを設定する
3. マイルストーンを設定する

ラベルの種類
- enhancement(機能改善)
- refactoring(リファクタ)
- feature(新機能の開発)
- bug(不具合)
- research(調査)

## 開発ブランチ作成ルール
リリースブランチから開発ブランチを作成する  
新機能の開発は`feature/issue番号`、バグフィックス、リファクタなどは`issue/issue番号`とする。  
```
例
master
  |-- release/vX.X
        |-- feature/XX(新機能の開発)
        |-- issue/XX(バグフィックスやリファクタリング) 
```