---
title: "PKCEによるログインCSRF対策"
slug: "authentication-pkce"
excerpt: "ホスト型ログイン画面を使う認証フローにPKCEを導入する方法"
hidden: false
createdAt: "Tue Oct 06 2026 00:00:00 GMT+0000 (Coordinated Universal Time)"
updatedAt: "Wed Dec 23 2026 02:43:36 GMT+0000 (Coordinated Universal Time)"
---
import Tabs from "@theme/Tabs";
import TabItem from "@theme/TabItem";

サンプルアプリを題材に、ホスト型ログイン画面を使う認証フローへPKCEを導入する方法を解説します。

:::info
PKCEは任意で利用できます。SaaSus Platform コンソールでPKCEを必須に設定することもできます。必須にする場合は、事前にアプリケーションをPKCEに対応させてください。
:::

## 概要

ホスト型ログイン画面を使うと、認証後遷移先に一時コードが渡され、アプリケーションはこれをトークンと交換します。第三者が用意した一時コードを被害者に交換させられると、ログインCSRF（認可コードインジェクション）攻撃が成立します。

PKCE（Proof Key for Code Exchange）は、一時コードをログインを開始したクライアントと紐付けることでこれを防ぎます。アプリケーションはログイン開始時に検証用の文字列（コードベリファイア）を生成し、そのハッシュ値（コードチャレンジ）だけをログイン画面に渡します。トークン交換時にはコードベリファイアを提示し、SaaSus Platform がこの組を照合します。別のセッション向けに発行された一時コードは交換できません。

従来方式とPKCE方式は、次の点が異なります。

- 従来方式：一時コードだけでトークンを取得します。
- PKCE方式：ログイン開始時にコードチャレンジを渡し、交換時にコードベリファイアを提示します。

## 処理フローの比較

従来方式は、一時コードだけでトークンを取得します。

```mermaid
%%{init: {'themeVariables': {'noteBkgColor': '#f5f5f5', 'noteBorderColor': '#cccccc', 'noteTextColor': '#333333'}}}%%
sequenceDiagram
    participant F as フロントエンド(React)
    participant B as バックエンド
    participant S as SaaSus Platform

    Note over S: ユーザーがログイン
    S-->>F: 1. 一時コードを付けて認証後遷移先へリダイレクト
    F->>B: 2. 一時コードを送信
    B->>S: 3. 一時コードで認証情報を取得
    S-->>B: 4. トークンを返却
    B-->>F: 5. トークンを返却
```

PKCE方式は、ログイン開始時にコードチャレンジを、交換時にコードベリファイアを追加します。

```mermaid
%%{init: {'themeVariables': {'noteBkgColor': '#f5f5f5', 'noteBorderColor': '#cccccc', 'noteTextColor': '#333333'}}}%%
sequenceDiagram
    participant F as フロントエンド(React)
    participant B as バックエンド
    participant S as SaaSus Platform

    F->>F: 1. コードベリファイアと<br/>コードチャレンジを生成
    F->>S: 2. コードチャレンジを付けて<br/>ログイン画面へリダイレクト
    Note over S: ユーザーがログイン
    S-->>F: 3. 一時コードを付けて<br/>認証後遷移先へリダイレクト
    F->>B: 4. 一時コードと<br/>コードベリファイアを送信
    B->>S: 5. 一時コードとコードベリファイアを<br/>トークンと交換
    S-->>B: 6. コードベリファイアを照合し<br/>トークンを返却
    B-->>F: 7. トークンを返却
```

## ログイン開始の受け口を設ける

PKCEを利用する場合は、アプリケーション側に `/login` のようなログイン開始の受け口を用意します。アプリケーションがコードベリファイアを生成・保存し、コードチャレンジを付けてログイン画面へ遷移するためです。

未ログイン時やログアウト時など、アプリケーションからログインを開始する導線を、この受け口へ集約することを推奨します。

SaaS 開発コンソールの「認証認可 > 認証詳細設定」画面で「認証設定」タブを開きます。
「PKCE 設定」の「ログイン時に PKCE を必須にする」を有効にし、このサンプルでは「PKCE 開始 URL（任意）」に `http://localhost:3000/login` を設定して保存します。
SaaSus Platformのログイン画面をコードチャレンジなしで直接開いた場合も、設定した開始URLを経由してPKCEを開始し、元の画面に戻れます。

### ログイン画面からの再開

PKCE必須時にコードチャレンジなしでログイン画面を開くと、SaaSus Platformは開始URLに `pkce_flow` を付けてリダイレクトします。
アプリケーションはコードベリファイアを生成して保存し、ログイン画面と同じオリジンの `/pkce-resume` に `pkce_flow`、`code_challenge`、`code_challenge_method=S256` を渡します。
SaaSus Platformは `pkce_flow` を照合し、元の画面を再開します。
コードベリファイアは `/pkce-resume` に送らず、アプリケーション側に保持します。

```mermaid
sequenceDiagram
    participant U as ブラウザー
    participant S as SaaSusログイン画面
    participant F as アプリケーション
    U->>S: チャレンジなしで画面を開く
    S-->>F: 開始URLにpkce_flowを付けて遷移
    F->>F: ベリファイアを生成・保存し、チャレンジを生成
    F->>S: /pkce-resumeにpkce_flowとチャレンジを送る
    S-->>U: 元の画面を再開
```

## パラメータの生成

PKCEで使うパラメータは次のように生成します。

- コードベリファイア（`code_verifier`）：32バイトの乱数をBase64URLエンコードした文字列（例として43文字）。
- コードチャレンジ（`code_challenge`）：コードベリファイアのSHA-256ハッシュをBase64URLエンコードした文字列。
- 変換方式（`code_challenge_method`）：S256。

Base64URLエンコードでは `+`、`/`、`=` を使いません。`+` を `-` に、`/` を `_` に置き換え、末尾の `=` を取り除きます。

## フロントエンド実装

### ログイン開始の受け口（/login）

- [Login.tsx](https://github.com/saasus-platform/implementation-sample-front-react/blob/main/src/pages/Login.tsx)

PKCEログインの受け口です。`/login` にアクセスすると `redirectToLogin` が呼ばれ、code_verifier の生成・保存と code_challenge の付与を行ってから SaaSus Platform のログイン画面へ遷移します。

本実装サンプルで動作確認を行う場合は、ブラウザで `http://localhost:3000/login` にアクセスすると、PKCE でのログインを開始できます。

### PKCEパラメータの生成とログイン開始

- [pkce.ts](https://github.com/saasus-platform/implementation-sample-front-react/blob/main/src/pkce.ts)

PKCEのパラメータ生成とログイン画面へのリダイレクトをまとめたファイルです。`redirectToLogin` はコードベリファイアを生成してセッションストレージに保存します。
通常はコードチャレンジと変換方式（S256）を付けてログインURLへ遷移し、`pkce_flow` を受け取った場合は `/pkce-resume` へ渡して元の画面を再開します。

コードベリファイアは認証後に同じタブで取り出すため、ログイン開始からコールバックまで同じブラウザーのタブを使用してください。

### 認証後遷移先画面（Callback）

- [Callback.tsx](https://github.com/saasus-platform/implementation-sample-front-react/blob/main/src/pages/Callback.tsx)

認証後遷移先では、保存しておいたコードベリファイアを取り出し（`consumePkceCodeVerifier`）、一時コードとともにバックエンド（`POST /credentials`）へ送信してトークンを取得します。

このサンプルは従来方式とPKCE方式の両方を試せるよう、コードベリファイアがない場合は従来方式の `GET /credentials` に分岐します。
PKCEのみを採用するアプリケーションでは、コードベリファイアがない場合はエラーとして扱い、ログインを最初からやり直してください。
PKCE方式でトークンを取得した後は、ユーザー情報の取得や画面遷移に既存の処理を利用できます。

## バックエンド実装

フロントエンドから受け取った一時コードとコードベリファイアを、トークンと交換します。サンプルでは、フロントエンドからのリクエストを受けるエンドポイント（`POST /credentials`）のハンドラでこの処理を実装しています。

### エンドポイント一覧

<div className="table-scroll">
  <table className="nowrap-table">
    <thead>
      <tr>
        <th>種別</th>
        <th>メソッド &amp; パス</th>
        <th>説明</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>一時コード交換</td>
        <td><code>POST /credentials</code></td>
        <td>フロントエンドから一時コードとコードベリファイアを受け取り、トークンと交換して返却します。</td>
      </tr>
    </tbody>
  </table>
</div>

サンプルアプリのエンドポイント（`POST /credentials`）の実装は次のとおりです。

<Tabs>
<TabItem value="go" label="Go" default>

```go
// フロントエンドで生成・保持した code_verifier と、ホスト型ログイン画面から
// 返却された一時コード（code）を受け取り、トークンへ交換する。
func exchangeCredentials(c echo.Context) error {
	var request struct {
		Code         string `json:"code"`
		CodeVerifier string `json:"code_verifier"`
	}
	if err := c.Bind(&request); err != nil || request.Code == "" || request.CodeVerifier == "" {
		return c.JSON(http.StatusBadRequest, echo.Map{"error": "invalid authentication request"})
	}

	// 認証フローに一時コード認証を指定し、一時コードとコードベリファイアを渡す。
	code := authapi.Uuid(request.Code)
	body := authapi.ExchangeAuthCredentialsJSONRequestBody{
		AuthFlow:     authapi.ExchangeAuthCredentialsParamAuthFlowTempCodeAuth,
		Code:         &code,
		CodeVerifier: &request.CodeVerifier,
	}

	res, err := authClient.ExchangeAuthCredentialsWithResponse(c.Request().Context(), body)
	if err != nil {
		c.Logger().Errorf("failed to exchange credentials: %v", err)
		return c.String(http.StatusInternalServerError, "internal server error")
	}
	// 401（PKCE検証失敗など）はそのままフロントへ返し、エラー表示させる
	if res.JSON401 != nil {
		return c.JSON(http.StatusUnauthorized, res.JSON401)
	}
	if res.JSON404 != nil {
		return c.JSON(http.StatusNotFound, res.JSON404)
	}
	if res.JSON200 == nil {
		c.Logger().Errorf("failed to exchange credentials: %s", res.Body)
		return c.String(http.StatusInternalServerError, "internal server error")
	}

	return c.JSON(http.StatusOK, res.JSON200)
}
```

</TabItem>
</Tabs>

#### 実装例リンク

以下のリンク先に、本エンドポイントの実装が含まれています。  
関数名で検索して該当箇所をご確認ください。

- **Go (Echo)**: [`exchangeCredentials`](https://github.com/saasus-platform/implementation-sample-api-go/blob/main/main.go)
- **その他の言語**: 準備中
