# キャッシュ制御
+ HTTPにはクライアントにレスポンス内容をキャッシュさせる仕組みがある。
+ キャッシュしている場合がわかっている場合、サーバーは`304 Not Modified`を返す。

## 参考
+
+


## Last-Modifiedヘッダー / If-Modified-Sinceヘッダー
1. Last-ModifiedヘッダーにHTTP-dateタイムスタンプ形式(Last-Modified: Mon, 22 Mar 2021 01:08:18 GMT)で最後にコンテンツが更新された日時を指定(サーバーサイド)
2. クライアントサイドは, サーバーにアクセスした際のLast-Modifiedヘッダーを記憶する.
3. 次回以降にIf-Modified-Since(Mon, 22 Mar 2021 01:08:18 GMT)をリクエストヘッダーに含めて送信.
4. サーバーサイドは、現在のコンテンツの最終更新日時とIf-Modified-Sinceヘッダーの日時を比較して、サーバーコンテンツの最終更新ヘッダーの方が最新ならば、`200 OK`を返し、古ければ`304 Not Modifled`を返す。

+ [クライアント] <-- (Last-Modified) -- [サーバー]
+ [クライアント] -- (If-Modifled) --> [サーバー] 

### 実装
```
from django.views.decorators.http import condition

def last_modifled_func(request, id):
  try:
    model = Model.objects.get(id=id)
  except Model.DoseNotExist:
    return None # コンテンツが存在しなければNoneを返す

  return model.updated_at


@condition(last_modifled_func=last_modifled_func)
def get(self, request, *args, **kwargs):
  ...


```