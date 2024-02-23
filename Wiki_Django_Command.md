# Django関連のコマンド

## 参考
+
+ 


## サーバ起動
+ `$ python manage.py runserver [port: default=8080]`

## DB関連

### マイグレーション作成
+ `$ python manage.py makemigrations`

### マイグレーション(DBへの更新)
+ `$ python manage.py migrate`

### マイグレーション状況の確認
+ `$ python manage.py showmigrations {app名}`

### マイグレーションのロールバック
+ `$ python manage.py migrate {app名} {差分バックアップtag名}`


