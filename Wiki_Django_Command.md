# Django関連のコマンド

## 参考
+
+ 


## サーバ起動
+ `$ python manage.py runserver [port: default=8080]`

## プロジェクト作成
+ `$ django-admin startproject {project_name=config} [{dirpath}=.]`

### 自動生成ファイル
+ manage.py
+ config/asgi.py
+ config/settings.py
+ config/urls.py
+ config/wsgi.py

## プロジェクト作成
+ `$ django-admin startproject {app_name} --settings {django_settings_module}`

### Djangoアプリの起動に必要なパス
+ PYTHONPATH
+ DJANGO_SETTINGS_MODULE

## アプリ作成
+ `$ python3 manage.py startup config .`

### 手動生成ファイル
+ {app_name}/admin.py
+ {app_name}/apps.py
+ {app_name}/migration/
+ {app_name}/models.py
+ {app_name}/tests.py
+ {app_name}/views.py
+ {app_name}/urls.py
+ {app_name}/forms.py
+ {app_name}/middlewares.py

## カスタムコマンドの作成
+ django.core.management.base.BaseCommandクラスを継承した管理コマンドを作成する.
+ 各アプリディレクトリのmanagement/commands/にモジュールを配置する.

## DB関連

### マイグレーション作成
+ `$ python manage.py makemigrations`

### マイグレーション(DBへの更新)
+ `$ python manage.py migrate`

### マイグレーション状況の確認
+ `$ python manage.py showmigrations {app名}`

### マイグレーションのロールバック
+ `$ python manage.py migrate {app名} {差分バックアップtag名}`


