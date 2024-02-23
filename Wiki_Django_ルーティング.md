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
  path('diary-list/', views.DiaryListView.as_view(), name="diary_list"),
  path('diary-detail/<int:pk>/', views.DiaryDetailView.as_view(), name="diary_detail"),
  path('diary-create/', views.DiaryCreateView.as_view(), name='diary_create'),
  path('diary-update/<int:pk>/', views.DiaryUpdateView.as_view(), name="diary_update"),
  path('diary-delete/<int:pk>/', views.DiaryDeleteView.as_view(), name="diary_delete"),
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

  def send_email(self):
    # メールを送信する
    name = self.cleaned_data['name']
    email = self.cleaned_data['email']
    title = self.cleaned_data['title']
    message = self.cleaned_data['message']
    
    subject = 'お問い合わせ {}'.format(title)
    message = '送信者名: {0}\n メールアドレス: {1}\n メッセージ:\n{2}'
               .format(name, email, message)
    
    from_email = 'xxx.@gmail.com'
    to_list = [
      'test1@example.com',
      'test2@example.com',
    ]
    cc_list = [
      email
    ]

    # メール送信クラス
    message = EmailMessage(subject=subject, 
                           body=message, 
                           from_email=from_email,
                           to=to_list,
                           cc=cc_list,
              )

    # 送信
    message.send()
```



