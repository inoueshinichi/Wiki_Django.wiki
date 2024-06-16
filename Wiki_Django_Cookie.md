# DjangoにおけるCookieの取り扱い方法
+
+

## 参考
+ 
+ 

## Cookieの取得方法
+ HttpRequestオブジェクトのCOOKIESディクショナリーを参照する
+ django/core/handlers/wsgi.pyから参照可能
```
cookies = request.COOKIES
# e.g. countを取得
count = cookies.get('count', 0) # Keyとデフォルト値を設定
```
+ COOKIESは`cached_property`デコレーターで定義された変数
+ Djangoからは, HTTP_COOKIESという生のCookieを取り出して, parse_cookie()で解析した結果

## Cookieの保存方法
```
response = HttpResponse()
response.set_cookie('count', 1)
return response
```

### set_cookieメソッド
+ set_cookie()内部では, クラス属性のcookiesでCookiesを管理する.
+ Cookiesは, SimpleCookiesというオブジェクト
+ django/http/cookies.py
```
def set_cookie(
    self,
    Key,
    value='',
    max_age=None,
    expires=None,
    path='/',
    domain=None,
    secure=False,
    httponly=Fakse,
    samesite=None,
)
```

