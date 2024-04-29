# ビューの基本
+ 役割・機能 : リクエストオブジェクトを受け取ってレスポンスオブジェクトを返す
+ 第1引数 : django.http.request.HttpRequestオブジェクト
+ 戻り値 : django.http.response.HttpResponseオブジェクト

## 参考
+
+

## ビューの種類
+ クラスベースビュー (推奨) : ClassView.as_view()で関数ビューに変換が必要
+ 関数ベースビュー (非推奨)

### 関数ベースビュー
+ メリット : 理解し易い
+ デメリット : 再利用しにくい

### クラスベースビュー
+ メリット : 再利用しやすい. 継承できる便利クラスがある. Mixinクラスが数多くある.
+ デメリット : コードの可読性が落ちる. 汎用ビューの種類に応じてオーバライドできるクラス変数やメソッドが異なる.
+ オーバーライド一覧を提示してくれるサイト : CCBV : https://ccbv.co.uk/
+ まず基本として汎用ビューのdjango.views.generic.base.Viewベースで書いておき、リファクタリング時に特化したビュークラスを利用するのが良い方針

#### 汎用ビュー

##### 基本汎用ビュー 
| モジュール | クラス名 | 用途 |
| :-- | :-- | :-- |
| django.views.generic.base | View | すべての基底 |
| django.views.generic.base | TemplateView | SSRレンダリングHTML生成特化 |
| django.views.generic.base | RedirectView | リダイレクト特化 |

##### 汎用ビュー
| モジュール | クラス名 | 用途 |
| :-- | :-- | :-- |
| django.views.generic.list | ListView | モデルオブジェクトの一覧表示に特化 |
| django.views.generic.detail | DetailView | モデルオブジェクトの詳細表示に特化 |
| django.views.generic.edit | FormView | フォーム利用に特化 |
| django.views.generic.edit | CreateView | モデルオブジェクトの登録に特化 |
| django.views.generic.edit | UpdateView | モデルオブジェクトの更新に特化 |
| django.views.generic.edit | DeleteView | モデルオブジェクトの削除に特化 |
| django.views.generic.dates | ArchiveIndexView | アーカイブ特化 |

##### 認証系ビュー
| モジュール | クラス名 | 用途 |
| :-- | :-- | :-- |
| django.contrib.auth.views | LoginView | ログイン機能特化 |


## オーバーライドできる代表的なクラス変数やメソッド

### クラス変数
| クラス変数名 | 用途 | 備考 |
| :-- | :-- | :-- |
| template_name | 利用するテンプレート名 | string |
| model | 利用するモデル | - |
| queryset | オブジェクトの一覧を取得する | - |
| pagenage_by | ページングする場合の1ページあたりの最大件数 | ListView |
| form_class | フォームオブジェクト | FormView |
| success_url | ログイン成功時のリダイレクト先URL | LoginView |
| fields | フォームで利用する各項目を格納するオブジェクト | FormView |

### メソッド
| メソッド名 | 用途 | 備考 |
| :-- | :-- | :-- |
| get_template_names | テンプレート名を動的に変更する | - |
| get_queryset | 取得するオブジェクトの一覧を動的に変更する | - |
| get_context_data | テンプレートに渡すコンテキストを動的に変更する | - |
| form_valid | フォームの検証に成功した場合 | FormView |
| form_invalid | フォームの検証に失敗した場合 | FormView |
| delete | DELETEメソッド | - |
| get | GETメソッド | - |
| post | POSTメソッド | - |

## 基本汎用ビューの例
+ TemplateViewクラスのオーバーライドメソッド
```
from django.contrib.auth import get_user.model
from django.views.generics import TemplateView
User get_user_model()

class IndexView(TemplateView):
  template_name = 'accounts/index.html'

  def get_context_data(self, **kwargs):
    context = super().get_context_data(**kwargs)
    # テンプレートにわたすコンテキストに「user_count」という変数を追加する
    context['user_count'] = user.objects.count()
    return context
```

## ログイン/ログアウト
+ ユーザー認証の方法は様々
+ アクセストークンの作成: django.contrib.auth.authenticate()

### セッション管理
+ アクセストークンの受信: django.contrib.auth.login()
+ セッションID(許可トークン)をDBに保存してセッションを確立する
+ SessionMiddlewareによってブラウザのCookieのsessionidにセッションIDを保存することでセッションを維持する
+ Cookieをクライアントに提供することで, ログイン可能となる

### ログイン後の処理手順
+ AuthenticationMiddlewareにより、リクエスト毎にCookieからセッションIDを取得.
+ セッションIDを素にセッションDBからユーザーログイン情報を取り出して, Userオブジェクトを取得する.
+ 内部的にuser属性がリクエストオブジェクトに設定される(ミドルウェアレベル)
+ ログインされていない場合, リクエストオブジェクト内にはUserオブジェクトの代わりにAnonymouseUserオブジェクトが設定される.
+ ログイン状態は, request.is_authenticated(bool)で判断する.
+ Userは常にTrue. AnonymousUserは常にFalse.

### ログアウト処理
+ django.contrib.auth.logout()
+ サーバセッションがクリアされ, リクエストのuser属性にAnonymouseUserオブジェクトがセットされる.

## LoginView/LogoutView
+ django.contrib.auth.views.LoginView
+ django.contrib.auth.views.LogoutView

```
// e.g. accounts/views.py

from django.contrib.auth import view as auth_views

class LoginView(auth_views.LoginView):
  template_name='accounts/login.html'

```

### セッション管理に関する専用変数
| 項目 | 内容 |
| :-- | :-- |
| LOGIN_URL | ログインページのURL |
| LOGIN_REDIRECTED_URL | ログイン後のリダイレクト先 |
| LOGOUT_REDIRECT_URL | ログアウト後のリダイレクト先 |

## LoginRequiredMixinクラスによるセッション管理の注入
```
django.contrib.auth.mixins import LoginRequiredMixin

class YourCustomView(TemplateView, LoginRequiredMixin):
  template_name = "your/path/to/index.html"

  def __init__(self, *args, **kwargs):
    super().__init__(*args, **kwargs)

  ...
```
+ 未ログインのユーザーがアクセスしようとした時に何かしらのペナルティを課すMixin(便利)
+ 未ログインユーザーがログイン: LOGINURLに自動リダイレクトする.
+ or raise_exception: Trueで, 403.htmlを返す.




