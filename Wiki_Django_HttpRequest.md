# HTTPRequestオブジェクトの基本

## 参考
+ 
+ 

## 基本
```
from django.http import HttpRequest
request = HttpRequest()
```

### プロパティ
+ request.method : `"GET"/"POST"/"PUT"/"DELETE"/"OPTION"/"PATCH"/"HEAD"`
+ request.headers : `HttpHeaders({'Content-Length': '12', ...})`
+ request.content_type : "application/json"/etc
+ request.GET : URLクエリーパラメーター `QueryDict({'page': ['1']})`
+ request.body : リクエストボディ(バイナリ) `b'{"message": "Hello World"}'`
+ request.POST : x-www-form-urlencoded形式のリクエストボディ `QueryDict({'email': ['hello@example.com']`})`
+ request.FILES : multipart/form-data形式のリクエストボディ `MultiValueDict({'user': ['inoue'])`


### メソッド
+ request.read() : file-likeオブジェクトを返す

