# Formの基本
+ 入力のバリデーションを行う (※メインの機能)
+ ユーザーの入力データを保持する (フロントエンドで代替可能)
+ テンプレートでHTMLのform要素の入力項目やエラーメッセージを出力する (フロントエンドで代替可能)
+ Formは必須でない. 認証系のスタンダードなフォームはDjangoが用意してくれている.


## 参考
+ 
+

## Form
1. 画面入力項目のname属性=Formのクラス変数名
2. Formに適切なバリデーション用メソッド(override)を用意する
3. 2.を行うことで, バリデーション実行時にFormが決まったルールに基づいて, 順次バリデーションメソッドを呼び出す.
4. OK -> cleaned_dataに検証済みデータを格納, NG -> _errorsにエラー内容を格納
5. テンプレート(システム)にFormオブジェクトを渡すことで, htmlからFormオブジェクトに関連した変数を参照できる(SSR用)

## Djangoが事前に用意しているForm
| 用途 | モジュール |
| :-- | :-- |
| ログイン用フォーム | django.contrib.auth.forms.AuthenticationForm |
| 登録用フォーム | django.auth.forms.UserCreationForm |

## Form用のフィールド
| Fieldクラス | 適用されるWidget | Form項目 |
| :-- | :-- | :-- |
| CharField | TextInput | テキストフィールド |
| IntegerField | NumberInput | 数値 "number" |
| EmailField | EmailInput | メールアドレス "email" |
| BooleanField | CheckBoxInput | チェックボックス |
| ChoiceField | Select | セレクトボックス |
| DateField | DateInput | テキストフィールド |
| TimeField | TimeInput | テキストフィールド |
| DateTimeField | DateTimeInput | テキストフィールド |
| FileField | ClearableFileInput | ファイル選択フィールド |
+ 検証ルールは, Wiki_Django_Modelを参照.
+ Formステージによる検証エラーの場合, django.forms.validationErrorをraiseすることで,
+ フォームオブジェクト内部の変数(_errors)にメッセージを追加することができる.
+ Formステージの検証を通過した場合, フォームオブジェクト内部の変数(cleaned_data)に値がはいる.

## 自分でFieldを定義したカスタムForm

```
// your/app/form.py

from django import forms

class InquiryForm(forms.Form):
  name = forms.CharField(label="お名前", max_length=30)
  email = forms.EmailField(label="タイトル", max_length=30)
  message = forms.CharField(label="メッセージ", widget=forms.Textarea)
  
  def __init__(self, *args, **kwargs):
    super().__init__(*args, **kwargs)
  
    # name
    self.fields['name'].widget.attrs['class'] = 'form-control col-9'
    self.fields['name'].widget.attrs['class'] = 'form-control col-11'
    self.fields['name'].widget.attrs['placeholder'] = 'お名前をここに入力してください.'
   
    # email
    self.fields['email'].widget.attrs['class'] = 'form-control col-11'
    self.fields['email'].widget.attrs['placeholder'] = 'メールアドレスをここに入力してください'
    
    # title
    self.fields['title'].widget.attrs['placeholder'] = 'タイトルをここに入力してください'
    
    # message
    self.fields['message'].widget.attrs['class'] = 'form-control col-12'
    self.fields['message'].widget.attrs['placeholder'] = 'メッセージをここに入力してください'

  def send_email(self):
    # メールを送信する

    # 検証済みデータを取得
    name = self.cleaned_data['name']
    email = self.cleaned_data['email']
    title = self.cleaned_data['title']
    message = self.cleaned_data['message']
    
    subject = 'お問い合わせ {}'.format(title)
    message = '送信者名: {0}\n メールアドレス: {1}\n メッセージ:\n{2}'
               .format(name, email, message)
    
    from_email = 'xxx.@gmail.com'
    to_list = [
      'test1@example.com',
      'test2@example.com',
    ]
    cc_list = [
      email
    ]

    # メール送信クラス
    message = EmailMessage(subject=subject, 
                           body=message, 
                           from_email=from_email,
                           to=to_list,
                           cc=cc_list,
              )

    # 送信
    message.send()
```

## 既存の準備された検証用Formを用いたバリデーション
+ viewで行う
```
// app/view.py

// リクエストオブジェクトからPOSTリクエストによる
// ユーザー入力を受け取って既存フォームを用いて
// バリデーションを簡略化する

// 簡略化前
username: Optional[str] = request.POST.get('username')
password: Optional[str] = request.POST.get('password')

// 簡略化後 (上手に既存フォームの機能を活用する)
form = LoginForm(request.POST)
is_valid: bool = form.is_valid() # 検証トリガー

if is_valid:
    pass # Use valid data
else:
    # NGパターン: 例 再度ログイン画面を送る
    return TemplateResponse(
               request,
               'accounts/login.html',
               { 'form': form },
            )
```

## テンプレートでFormの内容を参照する方法
+ `{{ form }}`とテンプレート内で変数表示するだけで、入力データがセットされた入力項目を全て出力できる.
+ フィールドの出力順序は, Formクラスでフィールド定義をした順番になる
+ `{{ form }}`は, cssスタイルなどの細かい装飾が施せないという欠点がある.
+ 開発時には, 簡易的にフォームオブジェクトをレンダリングする用途が最適.
```
e.g.

// Bad Practice
<label for="id_username">ユーザー名:</label>
<input type="text" name="username" maxlength="255" required id="id_username" />
<label for="id_password">パスワード:</label>
<input type="password" name="password" required id="id_password" />

// Best Practice
{{ form }}
...
{% for field in form %}
  <div>
    {# --入力項目-- #}
    {{ field }}
    {% if field.errors %}
      {% for error in field.errors %}
        <div class="error-feedback">{{error}}</div>
      {% endif %}
    {% endif %}
  </div>
{% endfor %}

{# --全体エラーメッセージ-- #}
{% for non_field_error in form.non_field_errors %}
  <div class="error_feedback">
    {{ non_field_error }}
  </div>
{% endfor %}

```

## CSRF対策
+ `<form>`タグ内に`{% csrf_token %}`テンプレートを組み込む
+ 実態は`<input type='hidden' name="csrfmiddlewaretoken" value="ハッシュ値" />`
+ サーバ側からクライント側にハッシュ値を送っておいて, クライントから同じハッシュ値が届いたらOK. それ以外はNG
```
e.g.

<form action="URL" method="POST">
  {% csrf_token %}
</form>
```
