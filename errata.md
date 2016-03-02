## 『CakePHP2実践入門』正誤表
本書の以下の部分に誤りがありました。ここに訂正するとともに，ご迷惑をおかけしたことを深くお詫び申し上げます。

## 初版第1刷をお持ちの方（第2刷で修正済み）

### P.108 リスト5.32 23行目
誤

    'Friend.first_name' => $check['Friend']['last_name']

正

    'Friend.first_name' => $check['first_name']

### P.130 リスト6.5 4行目
誤

    あなたの購入履歴:<?php count($hoge_data); ?>件

正

    あなたの購入履歴:<?php echo count($hoge_data); ?>件

### P.136 表6.4 4行目 labelのオプション
誤

    string $name, array $options

正

    string $fieldName, string $text, array $options


### P.278 ソースコード
誤

    class UserIndexAction extends AppModel {

正

    class ActionUserIndex extends AppModel {

## 初版第1～2刷をお持ちの方（第3刷で修正済み）

### P.xi 目次
誤

    $useTableプロパティ──利用するモデルの指定

正

    $useTableプロパティ──利用するテーブルの指定

### P.82 見出し
誤

    $useTableプロパティ──利用するモデルの指定

正

    $useTableプロパティ──利用するテーブルの指定


### P.143 リスト6.14
誤

    // app/webroot/css/task.css

正

    /* app/webroot/css/task.css */


### P.196 11行目
誤

    Console/cake Migrations.migration all

正

    Console/cake Migrations.migration run all

### P.261 2行目
誤

    以後に続く<scirpt>タグが

正

    以後に続く<script>タグが

## 初版第1～3刷をお持ちの方

### P.127 リスト6.1
誤

    $this->ext = 'html';

正

    $this->ext = '.html';

### P.230 「独自に作成した検索処理をテストする」2段落目1行目
誤

    getLatestsメソッド

正

    getLatestメソッド