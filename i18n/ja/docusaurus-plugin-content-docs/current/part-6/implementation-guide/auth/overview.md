---
title: "認証API実装ガイド"
slug: "overview"
excerpt: "SaaSus Platform 認証APIを使った独自ログイン画面の実装ガイド概要"
hidden: false
createdAt: "Tue Mar 03 2026 00:00:00 GMT+0000 (Coordinated Universal Time)"
updatedAt: "Tue Dec 01 2026 07:50:40 GMT+0000 (Coordinated Universal Time)"
---

SaaSus Platform の認証 API を使って、独自のログイン画面を実装する方法を説明します。  
実装例は [サンプルアプリケーション](https://github.com/saasus-platform/implementation-sample-auth-api) を参照してください。

## サンプルの機能

サンプルは React と TypeScript のフロントエンド、Go のバックエンドで構成されています。  
メールアドレスまたはログイン ID によるログインのほか、次の機能を実装しています。

- 仮パスワードでログインした後のパスワード変更
- 認証アプリとメールによる多要素認証（MFA）のログイン、設定、無効化
- 端末記憶と記憶した端末によるログイン
- ユーザー情報の表示、トークン更新、ログアウト
- テナント属性を使ってユーザー名からメールアドレスを組み立てるログインの応用例

MFA、端末記憶、トークン更新などは、利用する SaaSus Platform 環境の設定に合わせて動作を確認してください。  
起動方法と前提条件はサンプルの README を参照してください。

## ログインの流れ

サンプルの通常ログインでは Secure Remote Password（SRP）を使います。  
ブラウザで署名を生成し、パスワード自体はバックエンドに送信しません。

```mermaid
sequenceDiagram
    actor U as ユーザー
    participant F as フロントエンド
    participant B as バックエンド
    participant A as SaaSus Platform Auth API
    U->>F: メールアドレスまたはログイン ID、パスワードを入力
    F->>B: POST /challenge（識別子、SRP_A）
    B->>A: SignIn
    A-->>B: PASSWORD_VERIFIER チャレンジ
    B-->>F: 署名の生成に必要な値
    F->>B: POST /verify（署名など）
    B->>A: RespondToSignInChallenge
    A-->>B: 追加チャレンジまたはトークン
    B-->>F: 追加チャレンジまたは HttpOnly Cookie
```

### フローの詳細

1. フロントエンドは `/challenge` でログインを開始し、チャレンジを受け取ります。
2. フロントエンドは署名を生成し、`/verify` で検証を依頼します。
3. 必要に応じて、パスワード変更、MFA、端末認証のチャレンジに応答します。
4. 認証完了後、バックエンドはトークンを Cookie に保存します。

新しいパスワードを設定する場合は、ブラウザからバックエンドに新しいパスワードを送ります。

| チャレンジ | サンプルの処理 |
| --- | --- |
| `PASSWORD_VERIFIER` | SRP で生成した署名を送信する |
| `NEW_PASSWORD_REQUIRED` | 新しいパスワードを設定する |
| `SOFTWARE_TOKEN_MFA`、`EMAIL_OTP` | 認証コードを入力する |
| `DEVICE_SRP_AUTH`、`DEVICE_PASSWORD_VERIFIER` | 保存した端末情報を使って端末を認証する |

チャレンジに `session` が含まれる場合は、次の応答にその値を引き継ぎます。  
これは認証の途中経過を識別する値で、ログイン後の Cookie とは別です。

## 独自画面の制約

- 確認コードを使い、利用者自身でパスワードを再設定する公開 API はありません。
- Google・SAML ログインでは、外部認証後に SaaSus Platform の提供画面へ戻ります。
- テナント招待メールのリンク先は SaaSus Platform の提供画面です。

## 関連ページ

- [認証 API を利用した基本実装](/docs/part-6/implementation-guide/auth/basic-sign-in)
- [テナント属性を使ったログインの応用例](/docs/part-6/implementation-guide/auth/advanced-sign-in)
- [認証セキュリティ・ポリシーの実装](/docs/part-6/implementation-guide/auth/security)
