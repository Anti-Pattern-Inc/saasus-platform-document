---
title: "認証 API を利用した応用例（テナント属性）"
slug: "advanced-sign-in"
excerpt: "テナント属性を使ったユーザー名によるログインの実装"
hidden: false
createdAt: "Tue Mar 03 2026 00:00:00 GMT+0000 (Coordinated Universal Time)"
updatedAt: "Tue Dec 01 2026 08:04:18 GMT+0000 (Coordinated Universal Time)"
---

テナント属性を使い、テナント内のユーザー名とテナント ID からメールアドレスを組み立ててログインする応用例を説明します。  
テナントごとに異なる `login_domain` を設定すると、ユーザー名は各テナント内で一意であればよく、別のテナントで同じユーザー名を使用できます。  
サンプルの基本ログインは、メールアドレスまたは SaaSus Platform のログイン ID を直接使用できます。  
この応用例は、そのログイン ID を使う方式とは別の実装です。

基本の認証フローは [認証 API を利用した基本実装](/docs/part-6/implementation-guide/auth/basic-sign-in) を参照してください。

## 前提条件

- テナントの文字列属性 `login_domain` を定義し、各テナントに `@example.com` のような値を設定する。
- ユーザーを、ユーザー名と `login_domain` を結合したメールアドレスで登録する。

たとえば、ユーザー名が `taro`、`login_domain` が `@example.com` の場合、`taro@example.com` として登録されたユーザーを認証します。  
テナント ID は画面で入力するか、ログイン URL の `?tenant_id=...` で指定します。

## ログインの流れ

1. フロントエンドはユーザー名、テナント ID、ブラウザで生成した SRP の公開値を、サンプルの `/challenge-id` に送信します。
2. バックエンドは `GetTenant` でテナント属性の `login_domain` を取得し、ユーザー名と結合します。
3. バックエンドは結合したメールアドレスと公開値を指定して `SignIn` を呼び出し、チャレンジをフロントエンドに返します。
4. 以降は基本ログインと同じように、フロントエンドで署名を生成し、`/verify` に送信します。

```typescript
const response = await apiClient.post('/challenge-id', {
  user_id: userId,
  tenant_id: tenantId,
  srp_a: srpA,
});
```

`/challenge-id` はサンプルのバックエンドに用意したエンドポイントです。  
パスワードは通常ログイン時の SRP 計算に使用し、バックエンドには送信しません。
