## 『CakePHP2実践入門』正誤表
本書の以下の部分に誤りがありました。ここに訂正するとともに，ご迷惑をおかけしたことを深くお詫び申し上げます。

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

