# ルーティングの基本
+
+ 

## 参考
+ 
+ 


## ルーティング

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



