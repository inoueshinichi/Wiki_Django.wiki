# キャッシュ制御
+ HTTPにはクライアントにレスポンス内容をキャッシュさせる仕組みがある。
+ キャッシュしている場合がわかっている場合、サーバーは`304 Not Modified`を返す。

## 参考
+
+


## Last-Modified / If-Modified-Since
1. サーバーサイドが, レスポンスヘッダーに`Last-Modified : <HTTP-dateタイムスタンプ形式>`を含めて最終更新日時を指定.
2. クライアントサイドは, サーバーにアクセスした際のLast-Modifiedヘッダーを記憶する.
3. クライアントサイドは, リクエストヘッダーに`If-Modified-Since: <記録したHTTP-dateタイムスタンプ>`を含めてサーバーサイドに送信.
4. サーバーサイドは、現在のコンテンツの最終更新日時とIf-Modified-Sinceヘッダーの日時を比較して、サーバーコンテンツの最終更新ヘッダーの方が最新ならば、`200 OK`を返し、古ければ`304 Not Modifled`を返す。
+ 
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

  return model.updated_at # Last-Modified: Mon, 22 Mar 2021 01:08:18 GMT


@condition(last_modifled_func=last_modifled_func)
def get(self, request, *args, **kwargs):
  ...

```


## ETag : <ハッシュ値> / If-None-Match : <ハッシュ値>
+ Last-Modifled / If-Modified-Since による日時でのキャッシュ制御には限界がある場合に使う.　処理の流れは同じ.
1. サーバーサイドが、`ETag: <ハッシュ値>`　をレスポンスヘッダーに含めて、レスポンスを送信。
2. クライアントサイドは, この<ハッシュ値>を記録する.
3. クライアントサイドは, 次回以降 `If-Modifled-Since : <ハッシュ値>`　をリクエストヘッダーに含めて送信.
4. サーバーサイドは、現在のコンテンツのハッシュ値とIf-Modifled-Sinceのハッシュ値を比較して、サーバーコンテンツの最終更新ヘッダーの方が最新ならば、`200 OK`を返し、古ければ`304 Not Modifled`を返す。

```
from django.views.decorators.http import condition, etag, last_modefied

def etag(etag_func):
  return condition(etag_func=etag_func)


def last_modifled(last_modified_func):
  return condition(last_modifled_func=last_modified_func)
```


## Expiresヘッダー
+ Expires: <HTTP-date> ヘッダー
+ (Last-Modified / If-Modified-Since), (ETag / If-None-Match)より実装が簡単.
+ クライアントサイドが単純にExpiresヘッダーを読み込むだけ.
+ サーバーサイドは, `response['Expires'] = ...`と記述するだけ.