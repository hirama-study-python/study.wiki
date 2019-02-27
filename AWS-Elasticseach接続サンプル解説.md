## 事前準備

### 1) 追加ライブラリのインストール

幾つかの追加ライブラリが必要になります。  

```
$ pip install boto3
$ pip install requests-aws4auth
```

正常にライブラリを pip で導入できたら  
バージョン名を確認し、 `requirements.txt` に追記しましょう。  

### 2) 実行時の環境変数の設定

boto3では環境変数からAWSのアクセストークンとシークレットを取得し、認証情報(credential)を作成します。  
PyCharmを利用してプログラムを実行する場合は、PyCharm上で環境変数を設定する必要があります。 

![](https://i.gyazo.com/9df921d5b332039191d41ff688966c22.png) 

赤枠の「Environment Value」横の「...」をクリック

![](https://i.gyazo.com/4a59627906117edd15640b9057ba9b35.png)

利用したいユーザーのアクセストークンとシークレットを確認し、  
以下のパラメーターを設定する  

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

設定が終わればプログラムを実行する。  