# キャッシュ制御
+ HTTPにはクライアントにレスポンス内容をキャッシュさせる仕組みがある。
+ キャッシュしている場合がわかっている場合、サーバーは`304 Not Modified`を返す。

## 参考
+
+


## Last-Modifiedヘッダー / If-Modified-Sinceヘッダー
+ Last-Modified: Mon, 22 Mar 2021 01:08:18 GMT
+ Last-Modifiedヘッダーの値には, HTTP-dateタイムスタンプ形式で最後にコンテンツが更新された日時を指定します
+ If-Modified-Since: Mon, 22 Mar 2021 01:08:18 GMT
+ クライアント側は、コンテンツにアクセスした際のLast-Modifledヘッダーの値を記録して、次回以降のアクセスの際にIf-Modified-Sinceヘッダーをリクエストヘッダーに含める。
+ サーバーは、現在のコンテンツの最終更新日時とIf-Modified-Sinceヘッダーの日時を比較して、コンテンツの最終更新ヘッダーのほうが新しければ、200 OKを返し、古ければ304 Not Modifledを返す。

```
[クライアント] <-- (Last-Modified) -- [サーバー]
[クライアント] -- (If-Modifled) --> [サーバー] 
```
