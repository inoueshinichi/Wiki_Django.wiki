# モデルの基本
+ Django ORM 機能　
+ DBのTable <-> モデル
+ TableのColumn <-> モデルクラス内部のクラス名
+ INSERT/UPDATE/DELETEなどのSQL文を一切書かない
+ ORMが内部でDBの種差を吸収してくれる
+ CREATE文やALTER文を書かずにモデル定義からテーブルを作成・変更する(マイグレーション機能)
+ Djangoを使った開発では, 「モデル作成」→「テーブル作成」の流れになる(通常とは逆)

## 参考
+
+


## モデルクラス
+ django.db.models.Modelクラスを継承する必要がある

```
from django.db import models

class Book(models.Model):
  class Meta:
    # テーブル定義
    db_table = 'book'

  # カラム定義
  title = models.CharField(verbose_name='タイトル', max_length=255, unique=True)
  price = models.IntegerField(verbose_name='価格', null=True, blank=True)

  def __str__(self):
    return self.title
```
+ `Meta.db_table`でテーブル名を定義していない場合, デフォルトのテーブル名「<app名>_<modelクラス名のスネーク記法>」がマイグレーション時につけられる.

## テーブルのカラム定義
+ django.db.models.fields.Fieldのサブクラスを利用する
+ 対応するカラムの型はDBの種類によって異なる

| Fieldクラス | SQLite3のカラム型 | MySQLのカラム型 | PostgreSQLのカラム型 | SQLServerのカラム型 | OracleDBのカラム型 | 意味 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| BooleanField | bool | - | - | - | - | bool型 |
| CharField | varchar(n) | - | varchar(n) | - | - | 固定長文字列 |
| TextField | text | - | text | - | - | 可変長文字列 |
| EmailField | varchar(254) | - | - | - | - | メールアドレス |
| IntegerField | integer | - | - | - | - | 整数型 |
| PositiveIntegerField | integer | - | - | - | 符号なし整数型 |
| FloatField | - | - | double precision | - | - | 浮動小数点型
| DateField | date | - | date | - | - | datetime.date型 |
| DateTimeField | datetime | - | timestamp with time zone | - | - | datetime型 |
| FileField | varchar(100) | - | - | - | - | メディアファイル |

### 全フィールドクラスで使える代表的なオプション

| オプション名 | 用途 |
| :-- | :-- |
| null | DBのNULL可否 |
| blank | フォームフィールドのブランク可否 |
| choices | フォームの選択肢を設定 |
| default | DBのデフォルト値を設定 |
| unique | DBの主キー制約 |
| verbose_name | フィールド名 |
| validators | バリデータを設定 |




