---
title: "PKCE必須設定に対応するSaaSアプリの実装"
slug: "pkce"
excerpt: "SaaSus Platform が提供するログイン画面で PKCE を必須にするための設定、ログイン開始、一時コードの交換、動作確認"
hidden: false
createdAt: "Wed Nov 11 2026 23:16:09 GMT+0000 (Coordinated Universal Time)"
updatedAt: "Mon Dec 21 2026 06:26:43 GMT+0000 (Coordinated Universal Time)"
---

## 1. PKCE の概要と設定方法

PKCE では、ログイン開始時に生成した秘密の乱数（verifier）と、そのハッシュ値（challenge）を使います。
SaaS アプリは challenge を SaaSus Platform が提供するログイン画面に渡し、認証後に受け取った一時コードと verifier を使ってトークンを取得します。
一時コードだけではトークンを取得できません。

この実装例では、ブラウザーで verifier を保持し、SaaS 自身のバックエンドで Auth API を呼び出します。
SaaSus Platform の API キーとシークレットキーはバックエンドにだけ設定します。

:::info 対象となる構成
PKCE 必須設定と `/pkce-resume` に対応したログイン画面、および `POST /credentials/exchange` に対応した Auth API が利用できる環境が前提です。
独自のログイン UI から `/sign-in` を直接呼び出してトークンを取得する方式は、[認証API実装ガイド](./auth/overview.md)を参照してください。
:::

### 開始 URL と認証後遷移先

次の URL は例です。
ログイン画面の URL は、利用する SaaS に発行された URL に置き換えます。

| 項目 | 設定例 | 用途 |
| --- | --- | --- |
| ログイン画面 | `https://auth.example.com/sign-in` | challenge を付けて移動する先 |
| 認証後遷移先 `callback_url` | `https://app.example.com/callback` | 認証結果のコードを受け取る先 |
| PKCE 開始 URL `pkce_start_url` | 空文字（画面では未指定） | 空文字の場合は `callback_url` で PKCE を開始 |
| SaaS 側のコード交換 API | `POST https://app.example.com/api/auth/exchange` | ブラウザーからバックエンドへコードと verifier を送る先 |

SaaS 開発コンソールの `/customize` にある「認証設定」タブで、「PKCE 設定」を保存します。
「ログイン時に PKCE を必須にする」と「PKCE 開始 URL」を設定できます。
開始 URL が空の場合は、「基本設定 > 認証後遷移先 (Callback URL)」の URL を使用します。
`pkce_required` を有効にする操作は、後述の検証とアプリの配置が完了してから行ってください。

開始 URL に指定できるのは空文字または HTTP(S) URL で、ユーザー名・パスワードやフラグメントを含む URL は指定できません。

`/callback` に開始処理と交換処理をまとめる場合、`pkce_start_url` は空文字にします。
開始専用ページを使う場合は、例えば `https://app.example.com/auth/start` を `pkce_start_url` に設定します。
開始専用ページは、アクセス時に既存セッションの有無にかかわらず PKCE を開始するため、`login=1` の判定は不要です。
`pkce_start_url` に `/callback` と同じ URL を設定した場合は、開始処理と認証後表示を区別する指定が必要です。
verifier を保存するオリジンは、callback のオリジンと揃えます。
`sessionStorage` はオリジンとタブごとに分かれるため、サブドメインやポートが違うページからは保存値を取得できません。

開始ページと callback は、未ログインでも開けるようにします。
ルーティングの認証ガードでログイン画面へ直接転送すると、PKCE を開始できず、リダイレクトを繰り返す原因になります。

### Auth API で設定する場合

API で操作する場合は、Auth API の `GET /v1/auth/sign-in-settings` と `PUT /v1/auth/sign-in-settings` を使います。
PUT の body は次の形式です。

```json
{
  "pkce_settings": {
    "pkce_required": true,
    "pkce_start_url": ""
  }
}
```

GET の応答には `pkce_settings` とその内部の両項目が含まれ、設定未作成時は `false` と空文字を返します。
PUT で `pkce_settings` を指定する場合は、`pkce_required` と `pkce_start_url` の両方を指定します。
保存済みの PKCE 設定はリクエストの値で上書きされるため、`false` と空文字を指定すると必須設定と開始 URL をリセットできます。
`pkce_settings` 自体を省略した PUT は、PKCE 設定を変更しません。

認証後遷移先の `callback_url` は、基本設定の `GET /v1/auth/basic-info` と `PUT /v1/auth/basic-info` で取得・保存します。
PKCE 設定の保存後はログイン画面が再ビルド・デプロイされるため、反映を確認してから動作を検証します。

### 必須設定による動作の違い

ログイン画面は、必須設定と入口 URL の challenge に応じて次の処理を行います。
通常ログイン・招待・AWS Marketplace で共通です。

| 必須設定 | 入口の PKCE パラメータ | 挙動 |
| --- | --- | --- |
| ON | なし | SaaS の開始 URL へ移動し、PKCE を準備して元の入口へ復帰 |
| ON | 有効な challenge と `S256` | その challenge を使って認証・コード発行 |
| OFF | なし | PKCE なしで従来の認証・コード発行を続行 |
| OFF | 有効な challenge と `S256` | PKCE 付きで認証・コード発行 |
| ON / OFF | 不正・片方だけの指定 | エラーを表示し、認証を進めない |

PKCE 付きで発行したコードは、保存済み verifier を使って `POST /v1/auth/credentials/exchange` で交換します。
PKCE なしで発行したコードは、従来の `GET /v1/auth/credentials` の対象であり、POST 交換には使えません。
このページの実装例は POST 交換を使うため、ログイン開始時に必須設定の ON/OFF にかかわらず challenge を付けます。
必須 OFF の直接アクセスで受け取ったコードに対応する verifier がない場合は、そのコードを交換せず、新しい PKCE フローを開始します。

PKCE 必須設定が ON の場合、ログイン画面は入口と一時コードの発行直前に PKCE パラメータを確認します。
入口で両方のパラメータがない場合は SaaS 側の開始 URL へ移動し、発行直前に保存済みの challenge がない場合はエラーになります。
Auth API が受け付けるすべてのコード発行を、PKCE 付きに制限する設定ではありません。

## 2. ログインフロー

### アプリからのログインと直接アクセス

アプリのログインボタンから開始する場合は、verifier を保存してから challenge 付きでログイン画面へ移動します。
認証が終わると callback に `code` が返り、アプリがコード交換を行います。

PKCE 必須設定が ON のログイン画面を challenge なしで直接開くと、SaaS アプリの開始 URL に `login=1` と `pkce_flow` が渡されます。
現在のログイン画面は `pkce_start_url` を指定した場合も `login=1` を付けますが、開始専用ページではその値を無視できます。
`pkce_flow` は開始専用ページでも `/pkce-resume` へ返す必要があります。
アプリは PKCE を開始し、設定済みのログイン画面と同じオリジンにある `/pkce-resume` へ、challenge と受け取った `pkce_flow` を返します。
任意の戻り先 URL をクエリから受け付ける実装にはしません。

```mermaid
sequenceDiagram
    participant B as ブラウザー
    participant H as ログイン画面
    participant S as SaaS の開始ページ
    participant C as SaaS の callback
    participant A as SaaS のバックエンド
    participant P as Auth API
    B->>H: ログイン画面や招待の入口を直接開く
    H->>S: login=1 と pkce_flow
    S->>S: verifier を生成して保存
    S->>H: /pkce-resume に challenge と pkce_flow
    H->>H: 保存した元の入口に復帰
    B->>H: ログインや登録を完了
    H->>C: code
    C->>A: code と verifier
    A->>P: 署名付き POST /credentials/exchange
    P-->>A: トークン
    A-->>C: SaaS のセッションを確立
```

ログイン画面は、元の URL を自身の `sessionStorage` に10分間保存します。
この期限は認証前の開始・復帰に適用されます。

### アプリ側で扱うパラメータ

| パラメータ | 生成元と用途 | 取り扱い |
| --- | --- | --- |
| `code_verifier` | SaaS アプリが生成する秘密の乱数 | SaaS 側に保存し、コード交換時のリクエスト body にだけ含める |
| `code_challenge` | verifier の SHA-256 を base64url に変換した値 | ログイン画面へのクエリに含める |
| `code_challenge_method` | challenge の生成方式 | `S256` を指定する |
| `login=1` | 開始処理と認証後表示を兼ねるページへの開始指定 | 共用ページではログイン済みでも新しいフローを開始する。開始専用ページでは判定不要。本人確認の証明には使わない |
| `pkce_flow` | ログイン画面が生成する継続用の識別子 | 値を変更せず `/pkce-resume` に返す。verifier として使わない |
| `code` | 認証成功後に発行される一時コード | 保存した verifier とともにバックエンドで交換する |

verifier は、32 byte の暗号学的乱数をパディングなしの base64url にすると43文字になります。
challenge は `base64url(SHA-256(verifier))` で生成します。
`Math.random()` や固定文字列は使用しません。

### 開始とコード交換の判定順序

開始専用ページでは、`login=1` や既存セッションを判定せず、PKCE を開始します。
開始処理を callback と共用する場合は、次の順序で判定します。

| 状態 | 処理 |
| --- | --- |
| `code` あり | 既存セッションや開始指定より先にコード交換を行う |
| `code` なし、`login=1` または `pkce_flow` あり | 保存済みセッションがあっても PKCE を開始する |
| `code` なし、開始指定なし、未ログイン | PKCE を開始する |
| `code` なし、開始指定なし、ログイン済み | 通常の認証後画面を表示する |

`login=1` は新しいログインフローの開始指定です。
Google や SAML の既存セッションを使う場合など、パスワードの再入力を強制するものではありません。

## 3. ブラウザー側の実装例

次のコードを `pkce.ts` などに配置します。
`startLogin` は専用ページ・共用ページのどちらでも使い、`createCallbackHandler` は開始処理を callback と共用する構成で使います。
`LOGIN_URL` を自 SaaS のログイン画面に置き換え、`EXCHANGE_URL` に後述のバックエンド API を実装してください。
この例では verifier の有効期間をアプリ側の方針として1時間にしています。
HTTPS またはローカル開発の `localhost` など、Web Crypto API を使える環境で実行します。

この例で通常ログインとログイン画面への直接アクセスに対応できます。
AWS Marketplace と連携する場合だけ、第7章の変更を加えてください。

```typescript
const LOGIN_URL = 'https://auth.example.com/sign-in';
const EXCHANGE_URL = '/api/auth/exchange';
const STORAGE_KEY = 'example-saas.pkce';
const MAX_AGE_MS = 60 * 60 * 1000;

type CallbackResult = {
  status: 'redirecting' | 'authenticated';
};

function single(params: URLSearchParams, name: string): string | null {
  const values = params.getAll(name);
  if (values.length > 1) throw new Error('Duplicate authentication parameter');
  return values[0] ?? null;
}

function base64url(bytes: Uint8Array): string {
  return btoa(String.fromCharCode(...bytes))
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=+$/, '');
}

let starting: Promise<void> | undefined;

export function startLogin(
  params = new URLSearchParams(window.location.search),
): Promise<void> {
  if (starting) return starting;
  starting = (async () => {
    const flow = single(params, 'pkce_flow');
    if (flow !== null && !/^[a-f0-9]{64}$/.test(flow)) {
      throw new Error('Invalid continuation');
    }
    const destination = new URL(LOGIN_URL);
    if (flow !== null) {
      destination.pathname = '/pkce-resume';
      destination.search = '';
      destination.searchParams.set('pkce_flow', flow);
    }
    window.sessionStorage.removeItem(STORAGE_KEY);
    const verifier = base64url(crypto.getRandomValues(new Uint8Array(32)));
    const hash = await crypto.subtle.digest(
      'SHA-256',
      new TextEncoder().encode(verifier),
    );
    window.sessionStorage.setItem(
      STORAGE_KEY,
      JSON.stringify({ verifier, createdAt: Date.now() }),
    );
    destination.searchParams.set(
      'code_challenge',
      base64url(new Uint8Array(hash)),
    );
    destination.searchParams.set('code_challenge_method', 'S256');
    window.history.replaceState(null, '', window.location.pathname);
    window.location.replace(destination.toString());
  })().catch((error: unknown) => {
    starting = undefined;
    throw error;
  });
  return starting;
}

function consumeVerifier(): string | null {
  const raw = window.sessionStorage.getItem(STORAGE_KEY);
  window.sessionStorage.removeItem(STORAGE_KEY);
  if (!raw) return null;
  const saved: { verifier?: unknown; createdAt?: unknown } = JSON.parse(raw);
  if (
    typeof saved.verifier !== 'string' ||
    !/^[A-Za-z0-9_-]{43}$/.test(saved.verifier) ||
    typeof saved.createdAt !== 'number' ||
    Date.now() < saved.createdAt ||
    Date.now() - saved.createdAt >= MAX_AGE_MS
  )
    return null;
  return saved.verifier;
}

async function processCallback(
  isLoggedIn: () => Promise<boolean>,
): Promise<CallbackResult> {
  const params = new URLSearchParams(window.location.search);
  const code = single(params, 'code');
  const login = single(params, 'login');
  const flow = single(params, 'pkce_flow');
  if (code !== null) {
    if (!code) throw new Error('Authentication code is missing');
    const verifier = consumeVerifier();
    if (!verifier) {
      await startLogin(params);
      return { status: 'redirecting' };
    }
    window.history.replaceState(null, '', window.location.pathname);
    const response = await fetch(EXCHANGE_URL, {
      method: 'POST',
      credentials: 'same-origin',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ code, code_verifier: verifier }),
    });
    if (!response.ok) throw new Error('Authentication failed');
    return { status: 'authenticated' };
  }
  if (login === '1' || flow !== null || !(await isLoggedIn())) {
    await startLogin(params);
    return { status: 'redirecting' };
  }
  return { status: 'authenticated' };
}

export function createCallbackHandler(
  isLoggedIn: () => Promise<boolean>,
): () => Promise<CallbackResult> {
  let pending: Promise<CallbackResult> | undefined;
  return () => (pending ??= processCallback(isLoggedIn));
}
```

### PKCE 開始専用ページ

`pkce_start_url` に設定した専用ページでは、ブラウザー側の初期化後に `startLogin` を直接呼び出します。
`login=1` の有無や既存セッションによる分岐は追加しません。
`pkce_flow` は `startLogin` が読み取り、受け取っている場合は `/pkce-resume` に返します。

```typescript
await startLogin(new URLSearchParams(window.location.search));
```

認証結果は `callback_url` に返るため、callback 側には保存済み verifier を使うコード交換処理を実装します。
開始ページと callback を分けても、交換時の検証・verifier の削除・二重交換の防止は共通です。

### callback と共用するページ

`isLoggedIn` は、ユーザーがログイン済みかどうかを判定する関数です。
SaaS アプリ側で実装し、ログイン状態が有効かどうかを確認する既存の処理があれば利用できます。

ログイン済みのユーザーに再ログインを求めずに済むよう、`code` も開始指定（`login=1` または `pkce_flow`）もない場合だけ `isLoggedIn` を呼び出します。
`true` なら認証後の画面を表示し、`false` なら PKCE を開始します。

`code` がある場合は、ログイン状態を確認せずにコード交換を優先します。
一時コードの有効期間は発行から10秒のため、交換前に不要な API 呼び出しを挟まないでください。

React では、ページの描画とコード交換を分け、同じページインスタンスで1つの handler を使用します。
以下の `isLoggedIn` と `onAuthenticated` はアプリ側の関数です。
`onAuthenticated` で認証後の画面に遷移します。

Effect の再実行時には同じ Promise を共有し、クリーンアップ済みの Effect では画面遷移やエラー表示を行いません。

```tsx
const handler = useRef(createCallbackHandler(isLoggedIn));

useEffect(() => {
  let active = true;
  void handler.current()
    .then((result) => {
      if (active && result.status === 'authenticated') onAuthenticated(result);
    })
    .catch(() => {
      if (!active) return;
      setErrorMessage('Authentication failed. Please start login again.');
    });
  return () => {
    active = false;
  };
}, []);
```

Next.js などでは、ブラウザー側でルーターの初期化が終わってから呼び出します。
エラー画面には、新しいフローを開始するログインボタンを用意します。
ログイン開始中のボタンを無効化し、交換中に verifier を生成し直さないようにします。

開始から callback まで同じタブを使います。
必要なパラメータを取得した後、コード交換リクエストを送信する前に URL から `code` を除去します。

## 4. バックエンド側の実装例

### SaaS アプリのコード交換 API

SaaS 側に `POST /api/auth/exchange` を追加します。
このパスは実装例であり、SaaSus Platform が提供する API ではありません。
Auth API は SaaS アプリのセッション Cookie を自動で発行しません。
以下の JSON にある43文字の `code_verifier` は例です。
固定値は使わず、ログイン開始時に生成・保存した verifier を両方のリクエストで使用します。
ブラウザーから受け取る body は次の形式です。

```json
{
  "code": "temporary-code",
  "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
}
```

バックエンドでは次の処理を行います。

1. 自 SaaS のブラウザーからのリクエストであることを、許可した Origin と既存の CSRF 対策で確認する。
2. JSON body の `code` と `code_verifier` を検証する。空値や verifier の形式不正を拒否する。
3. サーバー側で署名し、Auth API の `POST /v1/auth/credentials/exchange` を呼ぶ。
4. Auth API の成功と、ID トークン・アクセストークンの存在を確認する。
5. 既存のセッション管理に従ってトークンを保存し、セッション ID を更新する。
6. ブラウザーへ HttpOnly・Secure 属性付きのセッション Cookie を発行し、`Cache-Control: no-store` を設定して `204 No Content` を返す。

Auth API に送る body には、バックエンド側で `auth_flow` を設定します。
ブラウザーから任意の認証フローや Auth API の URL を受け付ける必要はありません。

```json
{
  "auth_flow": "tempCodeAuth",
  "code": "temporary-code",
  "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
}
```

### Go SDK での一時コード交換

Go SDK の `auth.AuthWithResponse()` で作成したクライアントは、Auth API へのリクエストに署名します。
次の例では、`ExchangeAuthCredentialsWithResponse` を使って一時コードを交換します。
サーバーに `SAASUS_SAAS_ID`・`SAASUS_API_KEY`・`SAASUS_SECRET_KEY` を設定してください。
この関数は上記の3〜4に相当します。
HTTP ハンドラー側の入力検証、Origin・CSRF の確認、セッション保存、Cookie 発行はアプリ側で実装します。

```go
package authentication

import (
	"context"
	"errors"

	"github.com/saasus-platform/saasus-sdk-go/generated/authapi"
	"github.com/saasus-platform/saasus-sdk-go/modules/auth"
)

func Exchange(ctx context.Context, code, verifier string) (*authapi.Credentials, error) {
	client, err := auth.AuthWithResponse()
	if err != nil {
		return nil, errors.New("failed to initialize Auth API client")
	}
	body := authapi.ExchangeAuthCredentialsJSONRequestBody{
		AuthFlow:     authapi.ExchangeAuthCredentialsParamAuthFlowTempCodeAuth,
		Code:         &code,
		CodeVerifier: &verifier,
	}

	res, err := client.ExchangeAuthCredentialsWithResponse(ctx, body)
	if err != nil {
		return nil, errors.New("exchange request failed")
	}
	if res.JSON200 == nil || res.JSON200.IdToken == "" || res.JSON200.AccessToken == "" {
		return nil, errors.New("invalid exchange response")
	}
	return res.JSON200, nil
}
```

Go SDK の `GetAuthCredentialsWithTempCodeAuth` は GET で認証情報を取得するため、PKCE 付きの一時コードには使えません。
既存の callback でこの関数を使っている場合は、上記の POST 交換に切り替えてください。
[Auth API リファレンス](/docs/reference/auth-api)と利用中の SDK のインターフェースを確認してください。

:::note セッションの更新
リフレッシュトークンによるセッション更新には引き続き `refreshTokenAuth` を使用します。
この例の `tempCodeAuth` は一時コードの交換に使います。
:::

## 5. エラー処理とセキュリティ上の注意事項

| 状況 | アプリの対応 |
| --- | --- |
| callback に code があるが verifier がない・期限切れ | 受け取ったコードを交換せず、新しい verifier/challenge で PKCE を開始し直す |
| verifier 不一致、コード不存在・期限切れ・使用済み | 認証を完了扱いせず、GET 交換にも切り替えない |
| Auth API が 400 を返す | body と verifier の形式を確認する。ログには値を出さない |
| Auth API が 401 または 404 を返す | 署名エラーや交換拒否として処理する。404 の場合も認証失敗を扱えるようにする |
| ネットワーク障害や 5xx | エラーを表示する。同じコードを自動再送せず、新しいログインで復旧する |
| Storage や Web Crypto API が使えない | challenge なしでログインへ進めず、エラー表示する |

verifier は URL、ログ、エラーメッセージ、ログイン画面への送信に含めません。
HTTP クライアントのエラーオブジェクトにはリクエスト body が入る場合があるため、オブジェクト全体をログ出力しないようにします。

継続情報の期限が切れた場合は、元の入口からログインをやり直します。

## 6. 招待メールからのログイン（補足）

招待メールからのログインには、第3章の実装をそのまま使えます。
PKCE 必須設定が ON の場合、招待 URL に challenge がなければ、ログイン画面は招待を表示する前に SaaS アプリの開始 URL へ移動します。
アプリが `pkce_flow` と challenge を `/pkce-resume` に返すと、ログイン画面が招待 ID を含む元の URL を復元します。

新規ユーザーは登録、既存ユーザーはログインを経て招待を受諾します。
アプリは callback でコードを交換してからユーザー情報を取得します。
開始ページで招待受諾 API を呼び直す必要はありません。

## 7. AWS Marketplace 連携時の追加実装（任意）

新規登録が確定すると、callback には `code` だけが返ります。
既存ユーザーのログインでは、`code` と購入情報を識別する `registration_token` が返ります。
第3章の実装に次の変更を加えます。

### 7.1 戻り値に登録トークンを追加する

第3章の `pkce.ts` にある `CallbackResult` を次の型に置き換えます。

```typescript {3}
type CallbackResult = {
  status: 'redirecting' | 'authenticated';
  registrationToken?: string;
};
```

### 7.2 Marketplace 専用ログイン画面への遷移を追加する

`startLogin` の `const destination` から `if (flow !== null)` の閉じ括弧までを次のコードに置き換えます。
`pkce_flow` がある場合は、`/pkce-resume` への復帰を優先します。
verifier がない場合や期限切れの場合に `startLogin(params)` でログインをやり直す際も、登録トークンを専用ログイン画面に引き継げます。

```typescript {1,7-10}
    const registrationToken = single(params, 'registration_token');
    const destination = new URL(LOGIN_URL);
    if (flow !== null) {
      destination.pathname = '/pkce-resume';
      destination.search = '';
      destination.searchParams.set('pkce_flow', flow);
    } else if (registrationToken) {
      destination.pathname = '/sign-in/aws-marketplace';
      destination.search = '';
      destination.searchParams.set('registration_token', registrationToken);
    }
```

### 7.3 callback で登録トークンを取得する

`processCallback` の先頭にある `const params` から `const flow` までを次のコードに置き換えます。
URL からクエリを削除する前に、`single` で `registration_token` の重複を確認して値を取得します。

```typescript {3}
  const params = new URLSearchParams(window.location.search);
  const code = single(params, 'code');
  const registrationToken = single(params, 'registration_token');
  const login = single(params, 'login');
  const flow = single(params, 'pkce_flow');
```

### 7.4 コード交換後に登録トークンを返す

`processCallback` の `if (!response.ok)` とその直後の `return` を次のコードに置き換えます。
コード交換に成功した場合だけ登録トークンを返します。
関数末尾のログイン済みユーザー向けの `return` は変更しません。

```typescript {2-5}
    if (!response.ok) throw new Error('Authentication failed');
    return {
      status: 'authenticated',
      registrationToken: registrationToken ?? undefined,
    };
```

### 7.5 登録トークンの有無で認証後の遷移先を分ける

第3章の React の例で呼び出す `onAuthenticated` を次のように実装します。
登録トークンがある場合はアカウント選択画面に、ない場合は通常の認証後画面に遷移します。
`selectAccount` と `showHome` は SaaS アプリ側で実装してください。

```typescript {2-5}
function onAuthenticated(result: { status: string; registrationToken?: string }) {
  if (result.registrationToken) {
    selectAccount(result.registrationToken);
    return;
  }
  showHome();
}
```

紐付けを確定する前に、登録情報の有効性と、認証済みユーザーが対象アカウントを操作できることをバックエンドで確認します。

## 8. 動作確認項目

1. PKCE 必須設定と `/pkce-resume` に対応したログイン画面を利用できることを確認する。
2. SaaS の開始・callback・バックエンド交換 API を実装し、検証環境で先に確認する。
3. ログインボタン、ログアウト後の再ログイン、セッションタイムアウト後の遷移を SaaS 側の開始 URL に向ける。
4. 既存の API クライアントについても、PKCE 付きコードを POST 交換に切り替えていることを確認する。

検証環境で必須設定を OFF と ON に切り替え、ログイン画面に反映された後で次の項目を確認します。

- ログイン成功時に1回だけ POST 交換し、verifier と URL の code が削除される。
- 開始専用ページでは、`login=1` の有無や既存セッションにかかわらず PKCE を開始できる。
- callback と共用するページでは、保存済みセッションがあっても `login=1`・`pkce_flow` による開始要求を処理できる。
- どちらの構成でも、受け取った `pkce_flow` を変更せず `/pkce-resume` へ返す。
- MFA・新パスワード・Google・SAML の対応する各フローでログインできる。
- 招待や AWS Marketplace を利用する場合は、新規ユーザーと既存ユーザーの両方で想定した画面に遷移する。
- verifier 欠落・不一致、コード期限切れ・再利用、重複したパラメータで認証情報を更新しない。
- 別タブ、再読み込み、戻る操作で未開始のコードを受け入れず、必要なら元の入口から再開始できる。
- フレームワークによる Effect の再実行で交換が二重に走らない。

検証後に本番環境へアプリをデプロイし、PKCE 必須設定を有効にして、ログイン画面への反映を確認してください。
