# Djangoの概要

## 参考
+
+

## Djangoの構成要素
+ URLディスパッチャ
+ URLconf(urls.py)
+ ビュー(views.py)
+ モデル(models.py) ここにビジネスロジックを記述するファイル
+ テンプレート(SSR)
+ フォーム(form.py) 検証機能とDBへの入力を担当するが、主に検証機能が有能. 足りない部分はrestframeworkを使用する.
+ ミドルウェア(middlewares.py)
+ 設定ファイル(settings_common.py, settings_dev.py, settings_prod.py)
