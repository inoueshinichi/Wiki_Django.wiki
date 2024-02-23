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



