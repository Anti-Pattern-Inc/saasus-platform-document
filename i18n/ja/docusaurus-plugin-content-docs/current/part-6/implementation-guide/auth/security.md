---
title: "認証セキュリティ・ポリシーの実装"
slug: "security"
excerpt: "認証APIで取得したトークンの安全な管理とCSRF対策の実装"
hidden: false
createdAt: "Tue Mar 03 2026 00:00:00 GMT+0000 (Coordinated Universal Time)"
updatedAt: "Tue Dec 01 2026 08:51:50 GMT+0000 (Coordinated Universal Time)"
---

サンプルアプリケーションのトークン、端末情報、リクエストの管理方法を説明します。  
ログイン処理は [認証 API を利用した基本実装](/docs/part-6/implementation-guide/auth/basic-sign-in) を参照してください。

## トークンの保存と更新

サンプルは ID トークン、アクセストークン、リフレッシュトークンを HttpOnly Cookie に保存します。  
HttpOnly 属性により、JavaScript から Cookie の値を読み取ることはできません。

Cookie は `SameSite=Strict`、`Path=/` で設定します。  
`APP_ENV=local` 以外では `Secure` 属性を付けるため、HTTPS で通信してください。

ID トークンとアクセストークンの Cookie の保存期間は 1 時間です。  
リフレッシュトークンの Cookie の保存期間は SaaSus Platform の設定値から取得し、最大 400 日に制限します。  
ブラウザが Cookie を早く削除する場合もあり、Cookie の保存期間とトークンの有効期間は別です。  
更新時にリフレッシュトークンの Cookie の期限は延長しません。

対象 API は `GetUserInfo` で ID トークンを確認します。  
401 が返った場合、フロントエンドはリフレッシュトークンによる更新を一度試します。  
ログアウト時は `RevokeToken` でリフレッシュトークンを無効化し、成功後に Cookie を削除します。

端末記憶を利用した場合、トークン更新時に端末キーが必要になるため、アクセストークンに端末キーが含まれていれば、リフレッシュトークンとともに保存します。  
サンプルでは、SaaSus Platform の提供ログイン画面と同じ形式で2つの値を連結して保存しています。

## CSRF 対策

Cookie を使う場合、ブラウザが自動的に Cookie を送信するため、CSRF 対策が必要です。  
サンプルは `SameSite=Strict` に加え、POST リクエストの `Origin` と JSON の `Content-Type` を共通のミドルウェアで確認します。  
CSRF トークンは使用していません。

ローカル開発では `http://localhost:3000` を許可します。  
ローカル以外の環境では、フロントエンドのオリジンを `APP_ORIGIN` に設定してください。  
設定しない場合、バックエンドは起動しません。

実際のアプリケーションでは、構成に合わせて CSRF トークンの利用など、追加の対策を検討してください。

たとえば、Go の Echo で CSRF ミドルウェアを設定する例は次のとおりです。
この例はサンプルには含まれていません。

```go
// CSRF ミドルウェアの設定例
e.Use(middleware.CSRFWithConfig(middleware.CSRFConfig{
    TokenLookup: "header:X-CSRF-Token",
    CookiePath:  "/",
}))
```

この設定だけでなく、フロントエンドへのトークンの受け渡しと、状態を変更するリクエストのヘッダーへの設定も必要です。  
Cookie の属性やトークンの扱いは、アプリケーションの構成に合わせて検討してください。

## 端末情報

サンプルは端末キー、端末グループキー、端末認証用パスワードをブラウザの `localStorage` に保存します。  
通常のパスワードとは別に生成した端末認証用パスワードからブラウザで署名を生成し、パスワード自体は送信しません。

端末情報を保存する `localStorage` は同一オリジンの JavaScript から読み取れるため、XSS が発生した場合、端末認証用パスワードも読み取られるおそれがあります。  
保存先や有効期間は、アプリケーションの構成に合わせて検討してください。
