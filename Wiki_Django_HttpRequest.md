# HTTPRequestオブジェクトの基本

## 参考
+ 
+ 

### オブジェクトの生成
```
from django.http import HttpRequest
request = HttpRequest()
```

### メソッドの設定
+ request.method = `"GET"/"POST"/"PUT"/"DELETE"/"OPTION"/"PATCH"/"HEAD"`
+ request.headers = `HttpHeaders({'Content-Length': '12', ...})`