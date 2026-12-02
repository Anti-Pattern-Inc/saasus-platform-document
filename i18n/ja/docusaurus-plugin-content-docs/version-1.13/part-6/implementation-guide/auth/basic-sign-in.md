---
title: "認証APIを利用した基本実装"
slug: "basic-sign-in"
excerpt: "SaaSus Platform 認証APIを使ったログイン処理・ログアウト処理のフロントエンド・バックエンド実装"
hidden: false
createdAt: "Tue Mar 03 2026 00:00:00 GMT+0000 (Coordinated Universal Time)"
updatedAt: "Tue Dec 01 2026 07:47:43 GMT+0000 (Coordinated Universal Time)"
---

[サンプルアプリケーション](https://github.com/saasus-platform/implementation-sample-auth-api) のログイン、追加認証、トークン更新、ログアウトの処理を説明します。  
認証フローの概要は [認証 API 実装ガイド](/docs/part-6/implementation-guide/auth/overview) を参照してください。

以下の `/challenge` などはサンプルのバックエンドに用意したエンドポイントです。  
SaaSus Platform Auth API のエンドポイントとは異なります。

## ログインの開始

ログイン画面は、メールアドレスまたは SaaSus Platform のログイン ID とパスワードを受け付けます。  
ログイン ID をそのまま使用する場合、テナント ID の入力やメールアドレスへの変換は不要です。

フロントエンドは SRP の公開値 `SRP_A` を生成し、入力された識別子とともにバックエンドの `/challenge` に送信します。  
パスワードは送信しません。

```typescript
const srpHelper = new SRPAuthHelper();
const srpA = srpHelper.getLargeAValue();
const challengeResponse = await apiClient.post('/challenge', {
  username: account, // メールアドレスまたはログイン ID
  srp_a: srpA,
});
```

バックエンドは受け取った `USERNAME` と `SRP_A` を使い、SaaSus Platform の `SignIn` を `USER_SRP_AUTH` フローで呼び出します。  
`PASSWORD_VERIFIER` チャレンジを受け取ると、署名の計算に必要な値をフロントエンドに返します。

## 署名の生成と検証

フロントエンドはチャレンジの値とパスワードから署名を生成し、`/verify` に送信します。  
記憶済み端末がある場合は、端末キーも送信します。

```typescript
const challenge = challengeResponse.data;
const key = srpHelper.getPasswordAuthenticationKey(
  challenge.pool_name, challenge.username, password,
  challenge.srp_b, challenge.salt
);
const timestamp = getNowString();
const signature = srpHelper.getSignature(
  challenge.pool_name, challenge.username, challenge.secret_block, timestamp, key
);
const result = await apiClient.post('/verify', {
  username: challenge.username,
  signature,
  timestamp,
  secret_block: challenge.secret_block,
  session: challenge.session || '',
  device_key: getDevice(challenge.username)?.key,
});
```

バックエンドは `RespondToSignInChallenge` の `PASSWORD_VERIFIER` に署名などを渡します。  
チャレンジの応答に `session` が含まれる場合は、次の応答にもその値を指定します。  
認証結果が返る場合と、追加のチャレンジが返る場合があります。

## 追加チャレンジへの応答

`NEW_PASSWORD_REQUIRED` が返った場合、フロントエンドは新しいパスワードと `session` を `/new-password` に送ります。  
バックエンドは `RespondToSignInChallenge` に新しいパスワードを渡します。  
パスワード変更後にも MFA などの追加チャレンジが返る場合があるため、結果を確認します。

`SOFTWARE_TOKEN_MFA` または `EMAIL_OTP` が返った場合、認証コードと `session` を `/mfa` に送ります。  
バックエンドはチャレンジに応じて `SOFTWARE_TOKEN_MFA_CODE` または `EMAIL_OTP_CODE` を指定します。

ログイン後の画面では、認証アプリまたはメールによる MFA の設定と無効化ができます。  
メール方式は、メールアドレス認証のユーザーで、メール送信ドメインなどの設定が完了している場合に選択できます。  
サンプルは設定を確認できない場合もメール方式を選択不可にします。  
MFA の認証手段を利用できなくなった場合は、SaaS 運用コンソールで管理者が解除します。

## 端末記憶

端末記憶を利用する場合、認証後に端末キーと端末グループキーを受け取り、ブラウザで端末認証用パスワードと検証値を生成します。  
バックエンドは検証値などを `ConfirmDevice` に渡し、必要に応じて `UpdateDeviceStatus` で記憶状態を設定します。  
端末認証用パスワードはブラウザの `localStorage` に保存し、バックエンドには送信しません。

次回のログインでは端末キーを送信し、`DEVICE_SRP_AUTH` が返ると、保存した端末情報を使って SRP の署名を生成します。  
バックエンドは端末のチャレンジにも `RespondToSignInChallenge` で応答します。  
端末記憶の設定がユーザーによる選択の場合は、ログイン画面にチェックボックスを表示します。

## トークン更新とログアウト

認証完了時、バックエンドはトークンを HttpOnly Cookie に保存します。  
ログイン後の対象 API で 401 が返った場合、フロントエンドは `/refresh` でトークンの更新を一度試し、元のリクエストを再実行します。  
更新できない場合は再ログインが必要です。

ログアウト時は `/logout` から `RevokeToken` を呼び出し、成功後に Cookie を削除します。  
サンプルのトークン管理と CSRF 対策は [認証セキュリティ・ポリシーの実装](/docs/part-6/implementation-guide/auth/security) を参照してください。
