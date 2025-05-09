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


## x-www-form-urlencoded形式のデータの読み込み
```
// HTML
<form method="post" action="/accounts/">
  {% csrf_token %}
  <input type="text" name="username">
  <input type="text" name="email">
</form>

// 中身
POST /accounts/ HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 44


username=shibata&email=shibata%40example.com
```
+ bodyの中身がURLエンコード形式なので注意


## multipart/form-data形式のデータの読み込み
```
// HTML
<form method="POST" action="/accounts/" enctype="multipart/form-data">
  {% csrf_token %}
  <input type="text" name="username">
  <input type="image" name="icon_url">
  <button type="submit">{% trans "Post" %}</button>
</form>

// 中身
POST /accounts/ HTTP/1.1
Host: example.com
Content-Type: multipart/form-data;boundary="boundary"


--boundary
Content-Disposition: form-data; name="username"

shibata
--boundary
Content-Disposition: form-data; name="icon_url"; filename="profile.png"
Content-Transfer-Encoding: binary

contents of profile.png...
--boundary--
```

