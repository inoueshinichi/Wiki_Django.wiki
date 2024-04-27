# ルーティングの基本
+
+ 

## 参考
+ 
+ 

## ルーティング

### ルートURLConf
```
/config/settings.py
ROOT_URLCONF = `config.urls`
```

### URLディスパッチャの実態
+ django.core.handlers.wsgi.WSGIHandler
+ django.core.handlers.asgi.ASGIHandler

### プロジェクトからアプリへのルーティング
+ プロジェクトフォルダの`urls.py`に下記を追加

```
// {your_project}/urls.py

from django.urls import (
    path,
    include,
)

urlspattern = [
  path("/admin", admin.site.urls),
  path("", include("APP_NAME.urls"),
  path("/accounts", include("allauth.urls"), # アカウント認証用アプリ
]
```
+ リクセストされたURLにマッチするURLパターンが複数存在する場合, urlpatternsのリストの先頭に近いほうのviewが呼び出される.

### アプリからビューへのルーティング
+ アプリフォルダに`urls.py`を作成
+ `{app}/urls.py`に下記を追加

```
// {your_app}/urls.py

from django.urls import path
from .import views

app_name = "APP_NAME"

urlspattern = [
  path("", views.IndexView.as_views(), name="index"), # ビューに対応するhtmlファイルの名前
  path("inquiry/", views.InquiryView.as_views(), name="inquiry"),
]

```

### ルーティングURLに対応するビューの追加
+ アプリフォルダの`views.py`にルーティングURLに対応するビューを作成する

```
// {your_project}/{your_app}/views.py

from django.urls import reverse_lazy # URLの逆引き
from django.contrib import messages # ブラウザで応答 ERROR/WARNING/SUCCESS/INFO
from django.contrib.auth.mixins import LoginRequiredMixin # ログイン状態でないとアクセスできない仕組みを持つクラス
from django.core.mail import EmailMessage # Djangoのメール送信機能
from django.contrib import messages # メールのレスポンス用HTML

# forms
from .forms import InquiryForm
from .forms import DiaryCreateForm

# models
from .models import Diary

import logging
logger = logging.getLogger(__name__)

# 初期画面(基本)
class IndexView(generic.TemplateView):
    template_name = 'index.html'

# 問い合わせ画面(フォーム)
class InquiryView(generic.FormView):
  template_name = "inquiry.html"
  form_class = InquiryForm
  success_url = reverse_lazy('diary:inquiry') # 処理に問題がなかったときのリダイレクト先URL. 逆引きURL

  # override
  def form_valid(self, form):
    # フォームバリデーションを通過したら呼ばれるメソッド
    form.send_email()
    messages.success(self.request, 'メッセージを送信しました')
    logger.info('Inquiry sent by {}'.format(form.cleaned_data['name'])) # フォームバリデーションを通過した変数を取得する
    return super().form_valid(form)
```

## urlpatternsへのパスの指定方法
+ 指定方法は2種類ある
1. パスコンバータを使った書き方 -> django.urls.conf.path関数を用いてマッピングを行っている
2. 正規表現を使った書き方 -> django.urls.conf.re_path関数を用いてマッピングを行っている

```
urlspattern = [
  path("ここ!", views.{your_class_view}.as_views(), name="{view_html_name}"), # ビューに対応するhtmlファイルの名前
]
```

### パスコンバータを使ったURLパターン
+ {your_project}/{your_app}/urls.py
+ `int`, `str`, `path`, `slug`, `uuid`の5種類のコンバータを使う
+ 指定方法: `<パスコンバータ:変数名>`
+ パスコンバータ部分を省略すると`str`が適用される

| パスコンバータ | 意味 | 等価な正規表現の例 |
| :-- | :-- | :-- |
| int | 0または正の整数にマッチ | [0-9]+ |
| str | 空でない文字列にマッチ(ただし,「/」を除く) | [^/]+ |
| path | 空でない文字列にマッチ(ただし,「/」を含む) | .+ |
| slug | 半角英数字・ハイフン・アンダースコアのみで構成された文字列にマッチ(Laten1?) | [a-zA-Z0-9-_]+ |
| uuid | UUID型(8桁-4桁-4桁-4桁-12桁の16進数値)にマッチ | [0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12} |

## 正規表現を使ったURLパターン
```
from django.urls import re_path

urlpatterns = [
  re_path(r'^shop/(?P<book_id>¥d+)/$', shop_views.detail, name='shop_detail'),
]

## (?P<グループ名>パターン)
```

### URLconfのURLパターンの書き方の注意点
1. URLパターンの左端には「/」をつけない. 右端には「/」をつける. (※ から文字は例外)
2. クエリ文字を含むURLは, すべてクエリを除いたパターンにマッチする. URLパターンにクエリ文字は含めなくて良い.
3. `name`は,URLconfに登録されたURLパターンからURLを取得する(逆引き)のために, URLのパターンにつける任意の名前.
4. `name`は, urls.pyの中でユニークであることが望ましい.
5. 重複している場合, 後に登録しているものが優先される.

## URLconfgのエラーハンドリング
+ パターンマッチング失敗 -> handler404というビューを介して404.htmlを返す(Debugモード)
+ handler404 = django.conf.urlsのhandler404変数に設定されたビュー関数


 


