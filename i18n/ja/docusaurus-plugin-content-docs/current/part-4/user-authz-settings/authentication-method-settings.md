---
title: "認証方式の設定"
slug: "authentication-method-settings"
excerpt: ""
hidden: false
createdAt: "Mon Apr 15 2025 08:20:00 GMT+0000 (Coordinated Universal Time)"
updatedAt: "Mon Dec 21 2026 03:07:10 GMT+0000 (Coordinated Universal Time)"
---

このページでは、SaaSus Platform の「認証詳細設定」画面の「認証設定」タブで行える以下の認証関連機能の設定について説明します。

- ホスト型ログイン画面での PKCE 必須化
- パスワード要件の設定
- Google ログインの有効化
- セルフサインアップ（ユーザー自身による新規登録）の可否
- 信頼済みデバイスの記憶設定

## ホスト型ログイン画面での PKCE 必須化

ホスト型ログイン画面で PKCE を必須にするか設定できます。
未設定の環境では既定で無効になっており、従来のログイン方式と PKCE の両方を利用できます。
有効にすると、PKCE を使わないログインでは一時コードが発行されません。

有効にする前に、SaaS アプリケーションで PKCE を実装してください。
ログイン開始時に `code_challenge` を渡し、一時コードをトークンに交換する際に `code_verifier` を渡す必要があります。
フロントエンドとバックエンドの両方が対応していることを確認してください。
認証 API を直接呼び出す独自ログイン画面は、このホスト型ログイン画面の設定の対象外です。

PKCE 開始 URL には、アプリケーションで PKCE を開始する HTTP(S) の URL を設定します。
空欄の場合は設定済みの Callback URL が使われますが、アプリケーションに PKCE の処理が自動で追加されるわけではありません。

これらの設定は [UpdateSignInSettings](/ja/docs/reference/auth-api#tag/authInfo/operation/UpdateSignInSettings) でも変更できます。
`pkce_settings` を更新する場合は `pkce_required` と `pkce_start_url` の両方を指定してください。
`pkce_start_url` に空文字を指定すると Callback URL が使われます。
実装例は [PKCEによるログインCSRF対策](/ja/docs/part-6/implementation-guide/sample-application/authentication-pkce) を参照してください。

## パスワード要件の設定

パスワードの最小文字数や文字種（数字・特殊文字・大文字・小文字など）の要件を設定できます。

### 設定画面

![パスワード要件設定画面](/ja/img/part-4/user-authz-settings/authentication-method-settings/auth-password-policy.png)


## Googleログインの有効化

Googleログインを有効にするには、事前に Google Cloud Console での設定と SaaSus Platform への登録が必要です。  
詳しい手順は、[Google連携の設定手順](/ja/docs/part-4/user-authz-settings/google-linkage) を参照してください。

設定が完了すると、「認証詳細設定」画面の「認証設定」タブで Googleログインを有効化できるようになります。


## セルフサインアップの許可

ユーザーがログイン画面から自ら新規登録を行えるかどうかを設定します。

- 有効：ログイン画面に「新規登録はこちら」リンクが表示されます。
- 無効：管理者による招待が必要になります。

## 信頼済みデバイスの記憶

:::info
この機能は、SaaSアプリケーションに**多要素認証（MFA）機能を実装している場合**にのみ有効です。  
MFAの仕様と制約は[多要素認証（MFA）](/docs/part-3/saasus-platform-features/authentication#多要素認証mfa)を参照してください。

具体的なAPIの使い方や実装例は、[多要素認証の実装](/ja/docs/part-6/implementation-guide/sample-application/multi-factor-authentication) を参照してください。
:::

ユーザーの信頼済みデバイスを記憶するかどうかを設定します。  
多要素認証を設定しているユーザーの信頼済みデバイスが記憶されていると、2回目以降のログイン時に多要素認証をスキップすることができます。

### 設定画面
![remember-trusted-devices](/ja/img/part-4/user-authz-settings/authentication-method-settings/remember-trusted-devices.png)

**利用可能な設定オプションは以下の通りです。**  

| オプション               | 動作概要 |
|------------------------|------------------------------------------------------|
| **常に記憶する**     | ユーザーのデバイスは**すべて自動的に記憶**され、2回目以降のログイン時には多要素認証の入力がスキップされます。 |
| **ユーザーオプトイン** | ログイン画面で **「記憶する」** のチェックボックスを選択できるようになります。<ul><li>チェックを入れたデバイスのみ記憶されます。</li><li>次回以降のログイン時に多要素認証の入力がスキップされます。</li></ul> |
| **記憶しない**       | **毎回のログイン時に多要素認証の入力が必要** となります。 |
