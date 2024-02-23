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
+ デメリット : コードの可読性が落ちる. 汎用ビューの種類に応じてオーバライドできる変数やメソッドが異なる.
+ オーバーライド一覧を提示してくれるサイト : CCBV : https://ccbv.co.uk/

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



