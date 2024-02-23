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
+ メリット : 再利用しやすい. 継承できる便利クラスがある
+ デメリット : コードの可読性が落ちる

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
| django.views.generic.list | ListView | リスト表示特化 |
| django.views.generic.detail | DetailView | - |
| django.views.generic.edit | FormView | フォーム特化 |
| django.views.generic.dates | ArchiveIndexView | アーカイブ特化 |

##### 認証系ビュー

