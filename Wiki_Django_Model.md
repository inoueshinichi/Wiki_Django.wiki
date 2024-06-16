# DjangoのModelの基本
+ アプリケーションのロジックを記述するところ
+ ORM機能を持つ　
+ DBのTable <-> モデル
+ TableのColumn <-> モデルクラス内部のクラス名
+ INSERT/UPDATE/DELETEなどのSQL文を一切書かない
+ ORMが内部でDBの種差を吸収してくれる
+ CREATE文やALTER文を書かずにモデル定義からテーブルを作成・変更する(マイグレーション機能)
+ Djangoを使った開発では, 「モデル作成」→「テーブル作成」の流れになる(通常とは逆)
+ Webサイトに掲載するフォームとModelの関連性が高い場合, `ModelForm`クラスを使う.

## 参考
+
+

## フォーム連携に特化したモデルの作成
+ 下記1,2を用いる
+ フォーム: django.forms.Form
+ モデル: django.forms.models.ModelForm
+ ModelFormを継承したフォームは, 利用するモデルクラスとフィールド名をMetaクラス属性に定義する
+ Metaクラス属性に定義したフィールドを参照してフォームフィールドへの変換が行われる
+ モデルに定義したフィールドのうち, いくつかが画面入力の項目と一致する
+ モデルの登録や更新を行う用途に使う

```
## ModelFormを利用したユーザー登録画面のフォームクラス
from django.forms import models
from django.contrib.auth import get_user_model

user = get_user_model()

class RegisterForm(models.ModelForm):
    class Meta:
        model = User
        fields = ('username', 'email', 'password')
        widgets = { 'password': forms.PasswordInput(attr={ 'placeholder': 'パスワード' })
    
    password_2 = forms.CharField(
        label='確認用パスワード',
        required=True,
        widget=forms.PasswordInput(attr={ 'placeholder': '確認用パスワード' })
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields['username'].widget.attrs = { 'placeholder': 'ユーザー名' }
        self.fields['email'].required = True
        self.fields['email'].widget.attrs = { 'placeholder': 'メールアドレス' }
```

### ModelFormのバリデーションの流れ
+ バリデーションのトリガーは, `is_valid()`
1. フィールドのバリデーション
2. フォームのバリデーション
3. モデルのバリデーション(ユニーク制約などDB関連)

```
        [is_valid()]
             ↓
=============================
・フィールドに定義されたバリデーション
・下記, 1,2,3を違反していた場合, [_errors]にジャンプ
1. [to_python()] : 自作フィールドを作る時のみ意識する
2. [validate()] : 自作フィールドを作る時のみ意識する
3. [run_validators()] : フィールドのvalidations属性に文字種チェックなどの検証を設定している場合のみ実行
=============================
             ↓
=============================
・フォームに定義されたバリデーション
・下記, 1,2を違反した場合, [_errors]にジャンプ
1. [clear_<フィールド名>()] : overrideで派生クラス側で使用する. ※ 実行順序は, Formに定義されている順序
2. [clear()]: overrideで派生クラス側で使用する. DB用の生合成チェックを前段階で行うために使う. 検証違反の場合, ValidationErrorを_errorsに追加する. 
=============================
             ↓
=============================
・モデルに定義されたバリデーション
・下記, 1,2,3を違反した場合, [_errors]にジャンプ
1. [clear_fields()]
2. [clear()]
3. [validate_unique()]
=============================
```
1. フィールドに定義されたバリデーション
2. フォームに定義されたバリデーション
3. モデルに定義されたバリデーション
+ 上記の3つを合格した値は, cleaned_dataに格納される
+ cleaned_data: dict型
+ _errors: list型

#### validate_unique()メソッド
+ 実行可否フラグ: _validate_unique = True
+ ModelFormクラスの基底クラスであるdjango.forms.models.BaseModelFormクラスのclean()メソッドが, 上記の実行可否フラグをTrueにする.
```
// 基底クラス
class BaseModelForm(...):
    ....
    def clean(self):
        self._validate_unique = True
        return self.cleaned_date

// 間にModelFormクラスがある...

// 実装クラス
class RegisterForm(forms.ModelForms):
    ....
    def clean(self):
        super().clean() # ← ここ! BaseModelFormクラスのclean()メソッドが実行される
        # 下記に様々なバリデーションが実行される.
        ....
```

## ビューからModelFormを利用する方法
+ 1と2で異なる
1. 新規登録
2. 更新

### 1. 新規登録
+ POSTで送信されてきたパラメータ以外の値が必要な場合, ModelFormからFormを取り出してその値をsave()する必要がある
```
form = RegisterForm(request.POST)
if form.is_valid():
    user = form.save()

user = form.save(commit=False)
user.set_password(form.cleaned_data['password'])
user.save()
```

### 2. 更新
```
user = User.objects.get(pk=request.user.id)
form = ProfileForm(request.POST, instance=user)
form.save()
```

## 汎用のモデルの作成
+ django.db.models.Modelクラスを継承する
+ モデル=DBのテーブル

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

### フィールドクラスで使える代表的なオプション
+ DB制約
+ ModelFormを利用したときの画面上の表示名
+ バリデーションを定義

| オプション名 | 用途 |
| :-- | :-- |
| null | DBのNULL可否 |
| blank | フォームフィールドのブランク可否 |
| choices | フォームの選択肢を設定 |
| default | DBのデフォルト値を設定 |
| unique | DBのユニーク制約 |
| verbose_name | フィールド名 |
| validators | 文字種チェックなどのバリデーションを設定 |
| db_index | DBのインデックスを設定可否 |
| primary_key | 主キー |
| max_length | 文字列の最大文字列 |
| error_message | バリデーションNGの場合のエラーメッセージ |
| on_delete | 関連先のモデルオブジェクトが削除された際の挙動を規程 |
+ モデルにprimary_key=Trueのフィールドが定義されていない場合, [id]という名前のBigAutoField(レコードが登録されるたびに1からインクリメントされるフィールド)が暗黙的に主キーとなる
+ 複合キーを主キーにできない (Meta.constraintsにUniqueConstraintを指定するなどして代替可能)
+ 他テーブルへの1対1, 多対1, 多対多のリレーションも定義可能.
+ __str__メソッドで管理サイトの一覧画面やDjangoシェルなどに表示される文字列を定義する

## カラムのリレーション定義
+ 一対一
+ 多対一
+ 多対多

| リレーション定義 | Djangoのモデル定義 |
| :-- | :-- |
| 一対一 | OneToOneField |
| 多対一 | ForeignKey |
| 多対多 | ManyToManyField |

### 多対一と多対多の見分け方
+ 一方から見たときに相手を「同時に2つ以上」紐づけることができるかどうかで相手が「多」か否かが決まる.
+ 双方の立場から上記を行う.

### 多対一と外部キー
+ 「一」側のテーブルの主キーを参照する外部キーを「多」側のテーブルに設ける.

```
 | primary_key     |  Relation  | primary_key (A) |
 |-----------------|[Many] [One]|-----------------|
 | foreign_key (A) |----------->| ...             |
 | ...             |            | ...             |
 | ...             |            | ...             |
```

### OneToOneFieldの定義
+ django.db.models.fields.related.OneToOneFieldをどちらか一方のモデルに持たせる

```
// shop/models.py

from django.db import models

class Book(models.Model):
  # 本モデル
  class Meta:
    db_table = 'book'
  
  title = models.CharField(verborse_name='タイトル', max_length=255)


class BookStock(models.Model):
  # 本の在庫モデル
  class Meta:
    db_table = 'book_stock'

  book = models.OneToOneField(Book, verbose_name='本', on_delete=models.CASCADE)
  
  quantity = models.IntegerField(verbose_name='在庫数', default=0)
```
+ OneToOneFieldのフィールドを定義した側のモデルオブジェクトには, 関連先のモデルオブジェクトの主キーを扱うための`<OneToOneFieldのフィールド名>_id`属性が自動付与される

```
 |   book_stock    |                            | book               |
 |-----------------|  book_id:id(primary_key)   |--------------------|
 | id: int         |--------------------------->| id: int            |
 | quantity: int   |                            | title: varchar(255)|
 | book_id: bigint |
 ref id of book : book_id                       ref book_stock : book_stock or OneToOneFieldのrelated_name
 ref book : book
```

## ForeignKeyの定義
+ 「多」側にdjango.db.models.ForeignKeyのフィールドをもたせる

```
from django.db import models

class Publisher(models.Model):
  # 出版社モデル
  class Meta:
    db_table = 'publisher'

  name = models.CharField(verbose_name='出版社名', mex_length=255)


class Book(models.Model):
  # 本
  class Meta:
    db_table = 'book'

  title = models.CharField(verbose_name='タイトル', max_length=255)
  publisher = models.ForeignKey(Publisher, verbose_name='出版社', on_delete=models.PROTECT)
```

```
     | book                 |                 | publisher          |
     |----------------------|[Many]      [One]|--------------------|
     | id: int              | publisher_id:id | id: int            |
     | title: varchar(255)  |---------------->| name: varchar(255) |
     | publisher_id: bigint |
     ref primary-id of publisher : publisher_id       ref book : book_set or ForeignKeyのrelated_name
     ref publisher : publisher                

```

### 関連先のオブジェクトが削除された際の自信のオブジェクトの挙動を設定

| 設定値 | 説明 |
| :-- | :-- |
| django.db.models.CASCADE | 自身のレコードも削除される |
| django.db.models.PROTECT | 自身のレコードは削除されない |
| django.db.models.SET_NULL | このフィールドがnullに設定される if null is true |
| django.db.models.SET_DEFAULT | このフィールドがdefaultに設定される if default is true |

