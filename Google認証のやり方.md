# Firebase側準備
## フィンガープリント登録
keytool

## sign in method有効化

## Google APIsのOAuth同意画面設定

# コード側準備
## パッケージインストール
pubspec.yaml
```
dependencies:
  google_sign_in: any  # add
  firebase_auth: any  # add
```

ターミナルで`$ flutter pub get`

## ログイン処理