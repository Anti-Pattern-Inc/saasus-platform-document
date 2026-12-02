# SaaSus Platform Document

This website is built using [Docusaurus 2](https://docusaurus.io/), a modern static website generator.

[wiki](https://github.com/Anti-Pattern-Inc/saasus-platform-document/wiki)

### Installation
１、saasus-dev-envリポジトリのディレクトリへ移動
```
cd saasus-dev-env
```
２、saasus-platform-documentリポジトリをcloneする
```
git clone git@github.com:Anti-Pattern-Inc/saasus-platform-document.git
```
３、リポジトリに移動
```
cd saasus-platform-document
```
4、apiのymlファイルをコピーしてくる
```
sh copy.sh
```
５、コンテナを立ち上げる
```
docker-compose up -d
```
６、コンテナへ入って、npm installを実行
```
docker exec -it {コンテナID} bash
/usr/src/app# npm install
```
７、開発サーバー立ち上げ、localhost:3000でアクセスできる
```
npm run start -- --host 0.0.0.0
```

### Update Implementation(Optional)

※ この手順は、変更内容を自動で反映させたい場合に利用してください

Roo Codeのプロンプトで

```
i18n/ja/docusaurus-plugin-content-docs/current/
配下で新規作成、修正されているファイルを対象として
英語版とバージョン1.13（英語、日本語）に反映して

方法は以下を参考にして
.clinerules/document-management-guide.md
```

とすることで、修正内容を最新バージョンと英語版に反映させることが出来ます

※ ファイルを指定するばあいは、ファイルパスを指定してください

```
i18n/ja/docusaurus-plugin-content-docs/current/part-4/user-authz-settings/google-linkage.md
ファイルを対象として英語版とバージョン1.13（英語、日本語）に反映して

方法は以下を参考にして
.clinerules/document-management-guide.md
```
### AI 参照用ドキュメント生成（Gemini Gems 用）

AI エージェントが参照するナレッジファイルは、サイトの起動・ビルド・デプロイ時に生成します。
生成ファイルはGit管理しません。生成元のドキュメント、API定義と生成スクリプトはGit管理します。
手動で生成する場合は、次のコマンドを実行します。

```
make merge_gem
```

出力先（既存ファイルは上書き）：

- `static/ai-reference/knowledge.txt` --- AI 参照用ドキュメント（英語版）
- `static/ai-reference/knowledge.ja.txt` --- AI 参照用ドキュメント（日本語版）

英語・日本語の `current` と `api/` から生成します。

#### mainへのマージ時

日本語の `current`、`api/` 配下のYAML、生成スクリプトなどに変更があると、[Google Drive更新ワークフロー](.github/workflows/update-gem-knowledge.yml)が起動します。
ワークフローは `main` の内容から日本語版を生成し、Google Drive上の既存ファイルを更新します。
認証にはGitHub Secretsの `KNOWLEDGE_GCP_CREDENTIALS`、更新先には `KNOWLEDGE_DRIVE_FILE_ID` を使用します。
マージ後はワークフローの実行結果を確認してください。
サイトの公開はマージだけでは行われません。

#### サイトのデプロイ時

`npm run deploy` の実行前に `predeploy` が `make merge_gem` を実行し、日英のファイルを生成します。
その後、Docusaurusが生成ファイルを含むサイトをビルドして公開します。
生成に失敗した場合、デプロイは実行されません。
Google Driveの更新はデプロイとは別に実行されます。

公開後は、次のURLから生成ファイルを確認できます。

- `/ai-reference/knowledge.txt`
- `/ai-reference/knowledge.ja.txt`

### Build

```
$ npm run build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

### Deployment

Using SSH:

```
$ USE_SSH=true npm run deploy
```

Not using SSH:

```
$ GIT_USER=<Your GitHub username> npm run deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.
