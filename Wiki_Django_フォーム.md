# フォームの基本
+
+

## 参考
+ 
+

## フォームビューに対応するフォーム

```
// {your_project}/{app}/forms.py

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