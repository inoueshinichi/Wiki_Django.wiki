# HttpResponseの基本


## 参考
+ 
+ 


## 基本
```
from django.http import HttpResponse
response = HttpResponse(
  'Hello World',
  content_type='text/plain',
  status=200)

print(response) # b'Hello World'
```

### プロパティ
+ response.content : レスポンスボディをiteratorやbytes,文字列として指定
+ response.content_type : Content-Typeを指定. 'text/plain', 'application/x-www-form-urlencoded', 'multipart/form-data'
+ response.status : HTTPステータスコード

### ヘッダー制御
```
response['Cache-Control'] = 'max-age=3600'

print(response.items()) # dict_values([('Content-Type', 'text/plain), ('Cache-Control', 'max-age=60')])

del response['Cache-Control']
```

## クッキー制御
+ サーバー側からクライアント側に送るHTMLのCookieヘッダー Set-Cookie: <cookie-name>=<cookie-value>
+ set_cookie()
+ cookies
```
response.set_cookie('foo', 'bar', max_age=3600, expires=None, domain=None, httponly=True)

print(response.cookies) # <SimpleCookie: foo='bar'>

print(response.cookies['foo']) # <Marsel foo=bar; expire=Fri, 10 May 2019 08:18:22 GTM; HttpOnly; Max-Age=3600; Path=/>
```
+ max_age: リソースが最新であるとみなされる最大の時間を秒単位で指定する. 相対値
+ expires: リソースの有効期限. "Wed, 21 Oct 2015 07:28:00 GMT"のような形式の文字列. または, Pythonのdatetimeオブジェクト準拠.
+ domain: クロスドメインクッキーを設定したい場合に、相手先のドメインを指定。
+ httponly: TrueでクライアントのJSからCookieを操作できないようにする。(セキュリティ上、重要)

## レスポンスの種類
+ StreamingHttpResponse・・・チャンクデータ
+ FileResponse・・・Blobデータ
+ 
+ HttpResponseRedirect (302)
+ HttpResponseBadRequest (400)
+ HttpResponseForbidden (403)
+ HttpResponseNotFound (404)
+ HttpResponseNotAllowed (405)
+ HttpResponseServerError (500)