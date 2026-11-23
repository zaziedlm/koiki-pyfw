# ローカル Keycloak で OIDC／SAML の HTTPS を検証する

## 1. HTTPS を入れるタイミング

ローカルの HTTP 版では、realm・クライアント・テストユーザーを用意して、認証フローと属性マッピングを確認する。外部 IdP 接続に備え、Issuer や SAML の送信先が HTTPS で一致すること、アプリが IdP の証明書を検証できることを確認する段階で、HTTPS 版へ切り替える。HTTPS 必須のコールバック、Cookie、リバースプロキシまで再現する必要がある場合は、[KOIKI 側も HTTPS にする場合](#7-koiki-側も-https-にする場合)へ進む。

| 検証範囲 | ブラウザから見える URL | FastAPI から IdP への接続 |
| --- | --- | --- |
| HTTP での初期確認 | Keycloak は `http://localhost:8090` | `http://keycloak:8080` |
| このブランチの HTTPS 構成 | Keycloak は `https://localhost:8443`。KOIKI の画面は `http://localhost:3000`、API は `http://localhost:8000` | `https://keycloak:8443` |
| コールバックを含む HTTPS 検証 | Keycloak・KOIKI 画面・公開 API をそれぞれ HTTPS で公開 | IdP への接続を HTTPS にし、KOIKI 側のプロキシから upstream まで暗号化するかは検証要件に合わせて決める |

HTTP 版は [Keycloak を利用した SSO 開発環境](./keycloak_setup.md)を参照。Keycloak の realm の `Require SSL` は、Keycloak が受け付ける通信に関する設定。KOIKI のコールバック URL やブラウザの証明書信頼は個別に設定する。 [Keycloak Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/index.html#configuring-ssl-for-a-realm)

## 2. このブランチで行った変更

| 箇所 | 実施内容 |
| --- | --- |
| Keycloak の起動 | [unified Compose](../../docker-compose.unified.yml) の Keycloak 26.3.5 を `start --import-realm` に変更。従来の `8090:8080` を `8443:8443` に切り替え、`KC_HTTP_ENABLED=false` と `KC_HOSTNAME=https://localhost:8443` を設定した。 |
| Keycloak の TLS 終端 | `server.crt` と `server.key` を読み取り専用でマウントし、`KC_HTTPS_CERTIFICATE_FILE` と `KC_HTTPS_CERTIFICATE_KEY_FILE` で指定した。 |
| SAML realm | [realm-saml.json](../../docker/keycloak/realm-saml.json) の `attributes.frontendUrl` を `http://localhost:8090` から `https://localhost:8443` に変更。旧手順書には、永続ボリュームの既存 realm に旧 URL が残り、Keycloak が `invalid_destination`（HTTP 400）を返した記録がある。既存 realm の実体にも同じ URL を反映した。 |
| OIDC realm とクライアント | [realm-koiki.json](../../docker/keycloak/realm-koiki.json) は変更せず、`koiki-backend` と Authorization Code + PKCE（S256）を引き続き使用。公開 Issuer は Keycloak の hostname 設定で決まる。SAML クライアントの SP Entity ID と ACS も従来の HTTP の値を使用。 |
| アプリの信頼ストア | [FastAPI](../../Dockerfile.unified) と [Next.js](../../frontend/Dockerfile.unified) の unified ビルドに `INCLUDE_LOCAL_IDP_CA` を追加。ローカル向けプロファイルで mkcert ルート CA を登録する。 |

設定変更は `e65f646`、Windows と macOS の手順追記は `bb4eb32`。両 realm の初期 JSON では `sslRequired: "NONE"` のまま。unified 構成の IdP 側 HTTP リスナーを止める設定は、サーバーの `KC_HTTP_ENABLED=false`。realm 自体で HTTPS を必須にする試験を行う場合は、管理コンソールの **Realm settings → General → Require SSL → All requests** を別途設定する。［[Keycloak TLS 設定](https://www.keycloak.org/server/enabletls)・[hostname 設定](https://www.keycloak.org/server/hostname)］

## 3. 証明書と Docker ビルドの準備

| ファイル | 用途と配置 |
| --- | --- |
| `server.crt`、`server.key` | Keycloak が提示する TLS 証明書と対応する秘密鍵。両方を `docker/keycloak/certs/` に置く。 |
| `rootCA.pem` | TLS 証明書を発行した mkcert のルート CA 証明書。ホストに信頼登録し、公開証明書を `docker/certs/mkcert-rootCA.pem` と `frontend/docker/certs/mkcert-rootCA.pem` にコピーする。 |
| `nscacert.pem` | 社内ネットワークの HTTPS 通信に用いる CA。現行 Dockerfile は `docker/certs/` と `frontend/docker/certs/` にあるこの正確な名前のファイルを必須としている。承認済みの社内 CA を用意する。社内 CA が不要な環境でファイルを入手できない場合は、手元のビルド定義でこの CA の登録を任意にしてから進める。 |
| SAML IdP 署名証明書 | Keycloak が SAML レスポンスや Assertion に付けた XML 署名を SP が検証するための証明書。IdP メタデータから取得するか、静的設定の `SAML_IDP_X509_CERT` に設定する。 |
| OIDC の JWKS | Keycloak が発行する ID トークンの署名を検証するための公開鍵セット。FastAPI は `SSO_JWKS_URI` から取得する。 |

SAN には TLS 接続に使うホスト名が必要。ブラウザ用に `localhost`、Compose 内の FastAPI 用に `keycloak` が必要で、従来の手順では `127.0.0.1` と `host.docker.internal` も含めた。名前解決と公開 URL の設定は別途必要なので、検証の入口には以下で示す `localhost` を使う。CA の秘密鍵 `rootCA-key.pem` は mkcert の管理ディレクトリ内で保管する。Git に追加せず、配布物や Docker ビルドコンテキストにも入れない。 [mkcert README](https://github.com/FiloSottile/mkcert#root-ca)

社内 CA が不要な環境向けに Dockerfile を手元で調整する場合は、二つの `Dockerfile.unified` の `nscacert.pem` をコピーする処理をファイルが存在するときだけ実行する。FastAPI 側は `base` と `production` の両ステージ、Next.js 側は `base` が対象。mkcert ルート CA の登録処理と `update-ca-certificates` は引き続き実行する。

### Windows PowerShell

Docker Desktop を起動し、mkcert をインストールした端末でリポジトリルートから実行する。すでに証明書がある場合は、再発行前に現在のファイルの用途を確認する。

```powershell
New-Item -ItemType Directory -Force docker/keycloak/certs | Out-Null
mkcert -install
$mkcertRoot = (mkcert -CAROOT).Trim()
mkcert -cert-file docker/keycloak/certs/server.crt -key-file docker/keycloak/certs/server.key localhost 127.0.0.1 keycloak host.docker.internal
Copy-Item (Join-Path $mkcertRoot 'rootCA.pem') docker/certs/mkcert-rootCA.pem
Copy-Item (Join-Path $mkcertRoot 'rootCA.pem') frontend/docker/certs/mkcert-rootCA.pem
```

### macOS

```bash
# Homebrew を使う場合の初回インストール
brew install mkcert
mkdir -p docker/keycloak/certs
mkcert -install
mkcert_root="$(mkcert -CAROOT)"
mkcert -cert-file docker/keycloak/certs/server.crt -key-file docker/keycloak/certs/server.key localhost 127.0.0.1 keycloak host.docker.internal
cp "$mkcert_root/rootCA.pem" docker/certs/mkcert-rootCA.pem
cp "$mkcert_root/rootCA.pem" frontend/docker/certs/mkcert-rootCA.pem
```

Dockerfile でルート CA を OS の CA バンドルに登録する。FastAPI の HTTPX は `SSL_CERT_FILE`、Next.js の Node.js は `NODE_EXTRA_CA_CERTS` でそのバンドルを参照する。ブラウザにはホストの信頼設定が適用される。CA を差し替えたときは app と frontend を再ビルドし、サーバー証明書を差し替えたときは Keycloak を再作成して再確認する。 [HTTPX の環境変数](https://www.python-httpx.org/environment_variables/)

## 4. KOIKI と Keycloak の設定をそろえる

PowerShell の `unified-prod` 系コマンドは `.env.production` をコンテナに渡す。このファイルは Git 管理外。初回は [OIDC と共通設定の雛形](../../.env.example)から作り、[SAML の雛形](../../.env.saml.example)から必要な項目を統合したうえで、以下の値に置き換える。DB はローカル Postgres（Compose の `db:5432`）に合わせ、`SSO_STATE_SIGNING_KEY`、`SAML_RELAY_STATE_SIGNING_KEY` とアプリの秘密値をローカル用に設定する。SSO ユーザーが未登録の環境では、ローカル用の自動作成設定と許可ドメイン、または既存ユーザーへの紐付けを確認する。unified の `dev` と `optimized` でも Keycloak は HTTPS なので、使う場合は `.env` に同じ IdP 設定を入れる。

```dotenv
SSO_CLIENT_ID=koiki-backend
SSO_ISSUER_URL=https://localhost:8443/realms/koiki
SSO_AUTHORIZATION_ENDPOINT=https://localhost:8443/realms/koiki/protocol/openid-connect/auth
SSO_TOKEN_ENDPOINT=https://keycloak:8443/realms/koiki/protocol/openid-connect/token
SSO_JWKS_URI=https://keycloak:8443/realms/koiki/protocol/openid-connect/certs
SSO_DEFAULT_REDIRECT_URI=http://localhost:3000/sso/callback
SSO_ALLOWED_REDIRECT_URIS=http://localhost:3000/sso/callback
SSO_SIGNATURE_VALIDATION=true
SSO_SKIP_SSL_VERIFY=false

SAML_IDP_ENTITY_ID=https://localhost:8443/realms/koiki-saml
SAML_IDP_SSO_URL=https://localhost:8443/realms/koiki-saml/protocol/saml
SAML_IDP_SLS_URL=https://localhost:8443/realms/koiki-saml/protocol/saml
SAML_IDP_METADATA_URL=https://keycloak:8443/realms/koiki-saml/protocol/saml/descriptor
SAML_CERT_FETCH_STRATEGY=metadata
SAML_SKIP_SSL_VERIFY=false
SAML_SIGN_REQUESTS=false
SAML_SIGN_RESPONSES=true
SAML_SIGN_ASSERTIONS=true

SAML_SP_ENTITY_ID=http://localhost:8000/api/v1/auth/saml/metadata
SAML_SP_ACS_URL=http://localhost:8000/api/v1/auth/saml/acs
SAML_SP_SLS_URL=http://localhost:8000/api/v1/auth/saml/sls
SAML_DEFAULT_REDIRECT_URI=http://localhost:3000/auth/saml/callback
SAML_ALLOWED_REDIRECT_URIS=http://localhost:3000/auth/saml/callback
```

- **OIDC**。Keycloak の `koiki` → **Clients → koiki-backend** で、クライアントシークレットと `SSO_CLIENT_SECRET` を一致させる。Standard Flow と PKCE S256 を確認し、Valid Redirect URIs に `http://localhost:3000/sso/callback` が許可されていることを確認する。雛形のワイルドカードでも一致するが、上のアプリ設定例は検証に使う URL だけを許可している。
- **SAML**。Keycloak の `koiki-saml` のクライアント ID は `SAML_SP_ENTITY_ID` と同じ値。Valid Redirect URIs に `SAML_SP_ACS_URL` が必要。SLO を試す場合は、クライアントの Logout Service URL など使用するバインディングの設定を `SAML_SP_SLS_URL` と照合する。アプリの `SAML_DEFAULT_REDIRECT_URI` は ACS が処理を終えた後の画面 URL。SAML のクライアント設定の詳細は [SAML セットアップ](../saml/SAML_SETUP.md) を参照。
- **公開識別子と内部接続**。OIDC の `iss` と SAML の IdP Entity ID は公開側の `localhost:8443`。FastAPI から Token・JWKS・メタデータを取得するときは Compose 内部の `keycloak:8443` を使う。このブランチではアプリ側で取得 URL を明示している。コンテナ内の `localhost` はそのコンテナ自身を指す。
- **SAML メタデータ取得の試験**。上の例は `metadata` を指定しており、ログイン時の署名証明書取得に失敗すれば検知できる。ブランチで使用していた `auto` では、条件によって静的証明書にフォールバックする。固定証明書を使う試験は `static` と `SAML_IDP_X509_CERT` を使い、TLS によるメタデータ取得は別途確認する。 [SAML 証明書取得戦略](../saml/saml-certificate-strategies.md)

### 既存 realm があるとき

`--import-realm` は起動時に未作成の realm を取り込む。既存 realm があると JSON の変更は適用されない。ユーザーやクライアントを維持したまま移行するときは、以下の手順で保存済みの設定を更新する。 [Keycloak の realm インポート](https://www.keycloak.org/server/importExport#importing-a-realm-during-startup)

1. `https://localhost:8443/admin/` を開く。既存のローカル管理者でログインする。
2. `koiki-saml` → **Realm settings → General → Frontend URL** に `https://localhost:8443` を設定して保存する。`koiki` にも HTTP の Frontend URL を手動設定していた場合は、同じ HTTPS URL に更新するか、欄を空にしてサーバーの `KC_HOSTNAME` を使う。
3. 両 realm のクライアント設定と上のアプリ設定を照合する。Discovery の `issuer` と SAML メタデータの `entityID` や `Location` に旧 `http://localhost:8090` が残っていないことを確認する。

## 5. ビルド・起動と検証

同じ端末で別の KOIKI Compose 構成を動かしている場合は、切り替え元の構成を停止する。ホスト上のポートが重複し、同じ Compose プロジェクト名を使う場合は `keycloak_data` も共有される。PowerShell の例を以下に示す。macOS では先に `export ENV_FILE=.env.production` を実行し、同じ引数で `bash start-docker.sh` を使う。

```powershell
$env:ENV_FILE = '.env.production'
.\start-docker.ps1 unified-prod-build
.\start-docker.ps1 unified-prod
docker compose -f docker-compose.unified.yml --profile prod ps
docker compose -f docker-compose.unified.yml --profile prod logs --tail 100 keycloak
```

Keycloak の Compose ヘルスチェックは管理ポート `9000` の TCP 待受を確認する。IdP の証明書検証とプロトコルの確認は、以下の順に実施する。macOS では `curl.exe` を `curl` に読み替える。

### 5.1 ホストから HTTPS と公開 URL を確認する

```powershell
curl.exe -fsS --cacert docker/certs/mkcert-rootCA.pem https://localhost:8443/realms/koiki/.well-known/openid-configuration
curl.exe -fsS --cacert docker/certs/mkcert-rootCA.pem https://localhost:8443/realms/koiki-saml/protocol/saml/descriptor
```

- 管理コンソールをブラウザで開き、証明書の警告が出ないことを確認する。上の curl は指定した CA での信頼を確認し、ブラウザは端末の信頼ストアを確認する。
- Discovery の `issuer` が `https://localhost:8443/realms/koiki`、`authorization_endpoint` が同じ公開ホストであることを確認する。
- XML の `entityID` が `https://localhost:8443/realms/koiki-saml` で、`SingleSignOnService` と、使用する場合は `SingleLogoutService` の `Location` が公開 HTTPS URL であることを確認する。

Windows の Schannel 版 curl で `the revocation status is unknown` が出る場合は、Node.js に mkcert の公開 CA を渡して同じ URL を確認できる。Node.js の既定の証明書・ホスト名検証を有効にして取得する。

```powershell
$env:NODE_EXTRA_CA_CERTS = (Resolve-Path 'docker/certs/mkcert-rootCA.pem').Path
@'
async function main() {
  const base = 'https://localhost:8443/realms/';
  for (const path of [
    'koiki/.well-known/openid-configuration',
    'koiki-saml/protocol/saml/descriptor',
  ]) {
    const response = await fetch(base + path);
    if (!response.ok) throw new Error(path + ': HTTP ' + response.status);
    console.log(await response.text());
  }
}
main().catch(error => {
  console.error(error.cause ?? error);
  process.exitCode = 1;
});
'@ | node
```

### 5.2 FastAPI コンテナから TLS 検証付きで取得する

```powershell
docker compose -f docker-compose.unified.yml --profile prod exec -T app-prod python -c "import httpx, os; r = httpx.get(os.environ['SSO_JWKS_URI'], timeout=10); r.raise_for_status(); assert r.json()['keys']; print('JWKS OK')"
docker compose -f docker-compose.unified.yml --profile prod exec -T app-prod python -c "import httpx, os; from lxml import etree; r = httpx.get(os.environ['SAML_IDP_METADATA_URL'], timeout=10); r.raise_for_status(); root = etree.fromstring(r.content); assert root.get('entityID') == os.environ['SAML_IDP_ENTITY_ID']; print(root.get('entityID'))"
curl.exe -fsS http://localhost:8000/api/v1/auth/sso/health
curl.exe -fsS http://localhost:8000/api/v1/auth/saml/health
```

OIDC は `settings_valid: true`、`skip_ssl_verify: false`、`jwks_accessible: true` を確認する。`overall_status` の判定には JWKS の到達可否が含まれない。起動直後に `jwks_accessible: false` が出たら、Keycloak の Discovery が応答するまで待って再確認する。SAML ヘルスチェックは設定とライブラリ可用性の確認に使う。現行実装の `idp_metadata_accessible` は通信を実行せずに設定されるため、HTTPS 疎通の証跡には上のコンテナ内取得結果を使う。curl の `-k` やアプリの `*_SKIP_SSL_VERIFY=true` を使わずに確認する。

### 5.3 ブラウザから OIDC と SAML を個別に通す

`http://localhost:3000` を開く。セッションの影響を避けたい場合は、プロトコルごとに新しいプライベートウィンドウで開始する。テストユーザーの初期パスワードは対応する realm JSON を参照する。

| 確認 | 操作と合格条件 |
| --- | --- |
| OIDC | **SSO Sign In** から `koiki` の HTTPS ログイン画面に遷移し、`sso-user` でログインする。ブラウザが `/sso/callback` に戻り、バックエンドが HTTPS でコードを交換し、Issuer・署名等の検証後に KOIKI でログイン済みになる。 |
| SAML | **SAML Sign In** から `koiki-saml` の HTTPS ログイン画面に遷移し、`saml-user` でログインする。ブラウザが API の `/api/v1/auth/saml/acs` へ `SAMLResponse` を POST し、署名・送信先などの検証を経て `/auth/saml/callback` へ戻り、KOIKI でログイン済みになる。 |
| SAML SLO が対象の場合 | SLO を開始し、IdP のログアウト URL と SP の SLS が想定どおり呼ばれ、要件どおりにセッションが終了することを確認する。 |

ログインの判定には HTTP ステータスと画面遷移を記録し、認可コード、トークン、`SAMLResponse`、ログインチケット、Cookie の値は証跡から除く。終了時は `.\start-docker.ps1 unified-prod-down` で停止できる。

### 5.4 実ログインの検証記録（2026年11月23日）

Windows の Docker Desktop 上で、`prod` 構成を別の Compose プロジェクトに起動した。Keycloak 26.3.5 に新規ボリュームから両 realm をインポートし、KOIKI の既存ビルド済みイメージを使用した。テスト用 Chromium の信頼ストアに mkcert の公開ルート CA を登録した。FastAPI では OIDC／SAML とも TLS 検証を有効にし、SAML の署名証明書は `metadata` 戦略で取得した。

| 確認 | 結果 |
| --- | --- |
| HTTPS と公開 URL | ホストから OIDC Discovery と SAML メタデータを取得し、Issuer・Entity ID・SSO／SLO の広告 URL が公開側の `https://localhost:8443` を使用することを確認した。FastAPI コンテナからも内部 HTTPS URL 経由で JWKS とメタデータを取得できた。 |
| OIDC 実ログイン | `sso-user` で Keycloak にログインし、`/sso/callback` に復帰。`POST /api/sso/login` が HTTP 200 を返し、ダッシュボードへ到達した。`GET /api/auth/me` が HTTP 200 を返し、ログインしたテストユーザーを確認した。 |
| SAML 実ログイン | `saml-user` で Keycloak にログインし、`POST /api/v1/auth/saml/acs` が HTTP 303 を返した。`/auth/saml/callback` に復帰し、`POST /api/saml/login` が HTTP 200 を返した後、ダッシュボードへ到達した。`GET /api/auth/me` が HTTP 200 を返し、ログインしたテストユーザーを確認した。 |

今回の実ログインは IdP 側の HTTPS 構成で実施した。SAML SLO の実行と、KOIKI 側の ACS／コールバックも HTTPS にした構成は未検証。

## 6. 症状から確認箇所を特定する

| 症状 | 確認箇所・対応 |
| --- | --- |
| Keycloak が起動しない | Keycloak ログで、証明書・秘密鍵のパス、ファイルとしてマウントされているか、読み取り権限、証明書と秘密鍵の対応、8443／9000 の競合を確認する。 |
| ホストで証明書警告が出る | ブラウザの信頼ストア、証明書の有効期限、SAN の `localhost`、起動中の Keycloak が提示する証明書を確認する。 |
| FastAPI だけ `CERTIFICATE_VERIFY_FAILED` | `keycloak` が SAN にあるか、サーバー証明書を発行した CA と `mkcert-rootCA.pem` が一致するか、app の CA バンドルが再ビルドされたかを確認する。プロキシを設定した環境では `NO_PROXY` に `keycloak` が必要か確認する。 |
| OIDC `invalid_redirect_uri` | ブラウザが送った `redirect_uri`、Keycloak の Valid Redirect URIs、`SSO_ALLOWED_REDIRECT_URIS` を照合する。コード交換にも同じ `redirect_uri` を渡す。 |
| OIDC の Issuer 不一致 | Discovery が示す `issuer` と `SSO_ISSUER_URL` を比較し、realm の Frontend URL と `KC_HOSTNAME` を確認する。 |
| SAML が Keycloak 側で `invalid_destination` | AuthnRequest の Destination と IdP メタデータの SSO URL を照合する。旧 URL が出た場合は永続 realm の `Frontend URL` と `SAML_IDP_SSO_URL` を見直す。 |
| SAML が KOIKI の ACS で失敗 | Keycloak クライアント ID／SP Entity ID、レスポンスの Destination／Recipient、ACS の公開 URL、IdP の署名証明書を確認する。Dynamic metadata 利用時は [コンテナ内での取得](#52-fastapi-コンテナから-tls-検証付きで取得する)も確認する。 |
| SSO は戻るがアプリに入れない | 許可ドメイン、必須属性、ユーザー登録・紐付け、アプリログを確認する。SAML のユーザーテーブル経路は [SAML E2E ガイド](../saml/SAML_USER_TABLE_E2E_SETUP.md)を参照する。 |

## 7. KOIKI 側も HTTPS にする場合

外部 IdP が HTTPS の redirect URI／ACS を求める場合や、Secure Cookie、SAML のクロスサイト POST、HTTPS 画面からの API 呼び出しを確認するときは、画面と API を HTTPS で公開する。ローカルではリバースプロキシ、AWS では ALB で TLS を終端できる。ローカルのプロキシは、ALB 配下と同様に公開 URL とコンテナ内部の接続先が異なる状態を再現するために使う。既存の unified Compose に以下のプロキシ設定は含まれていない。

### ローカルで TLS 終端を再現する

1. 例えば `https://app.koiki.test` と `https://api.koiki.test` を決め、ホスト上でプロキシへ名前解決できるようにする。両方を SAN に含む mkcert 証明書を発行し、ローカルのリバースプロキシで TLS を終端する。画面を frontend の 3000、API を FastAPI の 8000 に転送する。プロキシで公開ホストと HTTPS スキームを正しく伝え、指定したプロキシからの転送ヘッダーだけをアプリで信頼する。
2. OIDC は `https://app.koiki.test/sso/callback` を Keycloak の有効な Redirect URI とアプリの `SSO_DEFAULT_REDIRECT_URI`、`SSO_ALLOWED_REDIRECT_URIS` に登録する。IdP の公開 URL を維持する場合、OIDC Issuer はそのまま使う。
3. SAML は ACS を `https://api.koiki.test/api/v1/auth/saml/acs`、SLS を `https://api.koiki.test/api/v1/auth/saml/sls` に設定する。Keycloak の ACS 許可設定や使用する SLO の URL を更新し、画面への戻り先も `https://app.koiki.test/auth/saml/callback` にそろえる。SP Entity ID は合意済みの識別子を使う。新しい HTTPS メタデータ URL を Entity ID に採用する場合は、Keycloak クライアント ID と `SAML_SP_ENTITY_ID` の両方を更新し、SP メタデータを再確認する。
4. フロントエンドでビルドに使う `frontend/.env.docker` の `NEXT_PUBLIC_API_URL` を公開 API の HTTPS URL に設定し、環境変数の上書きも確認する。FastAPI の `BACKEND_CORS_ORIGINS` に HTTPS の画面 Origin を設定し、Next.js を再ビルドする。ブラウザで HTTPS コールバックと ACS の POST が成功すること、Mixed Content がないこと、使用する Cookie の Secure／SameSite と CSRF 処理が想定どおりであることを確認する。

既存 HTTP 版 Keycloak の前にプロキシを置いて HTTPS 化する方法もある。Keycloak の公開 hostname を HTTPS の完全な URL に設定し、プロキシが転送ヘッダーを上書きし、Keycloak に対応する `KC_PROXY_HEADERS` を設定する。プロキシから Keycloak を HTTP にする方式では `KC_HTTP_ENABLED=true` が必要で、その HTTP ポートはプロキシが到達できる範囲に限定する。FastAPI が TLS 検証付きで IdP に到達することも対象なら、FastAPI の Token・JWKS・メタデータ取得を信頼済み HTTPS プロキシ経由にするか、Keycloak まで TLS を再暗号化する。 [Keycloak のリバースプロキシ設定](https://www.keycloak.org/server/reverseproxy)

### AWS の ALB で TLS を終端する場合

以下はインターネット向け ALB とプライベートサブネットの ECS タスクを使う構成例。ALB の受信 HTTPS と、FastAPI 等が外部 IdP に開始する HTTPS は独立した経路なので、接続元・接続先ごとに確認する。

| 通信経路 | 配置・設定 |
| --- | --- |
| ブラウザ → KOIKI | 公開 DNS を ALB に向け、HTTPS リスナーの TCP 443 に公開名をカバーする ACM 証明書を設定する。OIDC の redirect URI と SAML の ACS／SLS には最初から公開 HTTPS URL を登録する。SAML の POST は登録済みの HTTPS ACS に直接到達させる。 [ALB リスナー](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html) |
| ALB → Next.js／FastAPI | VPC 内部の HTTP でよい要件なら、例として `3000`／`8000` の HTTP ターゲットグループへ転送する。ターゲットのセキュリティグループでは ALB のセキュリティグループから必要な転送先・ヘルスチェックポートを許可する。Next.js から FastAPI に内部接続する場合は、その経路にも別途許可が必要。 [ALB のセキュリティグループ](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html) |
| ブラウザ → 外部 IdP | OIDC の認可画面と SAML の SSO／SLO は、ブラウザから外部 IdP の公開 HTTPS URL に到達する。SAML の通常のブラウザ経由の POST は KOIKI の公開 ACS に戻る。 |
| FastAPI → 外部 IdP | OIDC の Token・JWKS、動的取得を使う場合の SAML メタデータなど、サーバーが実際に呼ぶホストを洗い出す。直接接続なら呼び出し元タスクのセキュリティグループで必要な宛先への TCP 443 を許可し、DNS 解決と外向きルートを確認する。プロキシ経由なら、タスクからプロキシへの接続ポートと、プロキシから IdP の TCP 443 の両方を確認する。 [ECS の外向き接続](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/networking-outbound.html) |

ECS タスクから外部 IdP へ IPv4 で直接出る構成では、プライベートサブネットからパブリック NAT Gateway を経由するルートを用意する。IdP が接続元 IP を制限する場合は、実際にインターネットへ出る NAT Gateway やプロキシの公開 IP を確認し、複数の出口があればすべて登録する。FQDN 単位の送信制限が必要なら、セキュリティグループで表現できる IP／CIDR やプレフィックスリストと、FQDN を扱えるプロキシ等の役割を整理する。 [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) · [セキュリティグループのルール](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)

ALB からタスクまで暗号化が必要な場合は、ターゲットグループも HTTPS にしてターゲット側に証明書を用意する。この方式で ALB はターゲット証明書の有効性を検証しないため、バックエンドの証明書検証まで要求される場合は別途方式を決める。外部 IdP に接続する際の証明書検証は、呼び出し元コンテナの信頼ストアで行う。ALB の ACM 証明書の設定とは独立しており、外部 IdP 接続では TLS 検証を有効にする。 [ALB ターゲットグループ](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)

**アプリの設定と受入確認**

1. OIDC の公開 redirect URI と SAML の公開 ACS／SLS を、KOIKI の設定・公開メタデータ・IdP の登録値で照合する。OIDC の Issuer と SAML の IdP Entity ID は外部 IdP が提示する識別子を設定する。ブラウザ向けの `NEXT_PUBLIC_API_URL` と、Next.js サーバーが FastAPI を呼ぶ際の接続先を確認する。現行の SAML 用 Next.js API は `NEXT_PUBLIC_API_BASE_URL` を優先するため、OIDC と SAML の両方で意図した API に届くことを確認する。
2. Uvicorn の `FORWARDED_ALLOW_IPS` を使う場合は、直前の信頼できるプロキシの IP または CIDR に絞る。ALB 経由で `X-Forwarded-Proto: https` が反映され、FastAPI の `request.url` が公開側の HTTPS・ホスト名・パスになることを確認する。現行の SAML 処理は ACS／SLS の受信 URL を `request.url` から組み立てるため、内部 HTTP と判断されると SAML の送信先検証に影響する。 [ALB の転送ヘッダー](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/x-forwarded-headers.html) · [KOIKI の SAML リクエスト処理](../../app/services/saml_service.py#L995)
3. デプロイ先のタスクから IdP の DNS 解決、TCP 到達、TLS 証明書・ホスト名の検証、JWKS／メタデータ取得を確認する。OIDC の Token エンドポイントは実ログイン時の認可コード交換で確認する。IdP の障害を切り分ける際は、ALB 側のヘルスチェックとタスクからの外向き通信を別々に確認する。
4. ステージングの公開 HTTPS URL で OIDC と SAML の実ログインを行い、ACS の POST、画面への復帰、認証済み API、Cookie の属性と CSRF を確認する。SAML SLO が要件にある場合は、公開 SLS への到達と KOIKI・IdP 両方のセッション終了まで確認する。ローカルのプロキシで公開 URL と転送ヘッダーの扱いを先に確認できる。AWS 側は実際の ALB とタスクのネットワークで確認する。

## 8. 外部 IdP／AWS 向けビルド

`unified-prod-external-build` は外部 DB と外部 IdP（当時の想定は HENNGE）を使うイメージをビルドする。Compose の `prod-external` にはローカル Keycloak と Postgres が含まれず、`INCLUDE_LOCAL_IDP_CA=false` により mkcert CA を OS の信頼ストアに登録しない。ただし、現行の両 Dockerfile は `docker/certs/` 全体を `/tmp/build-certs/` にコピーする。このため、**ビルド元に `mkcert-rootCA.pem` があると、信頼ストアに未登録でも PEM ファイル自体が最終イメージに残る**。

外部向けにローカル CA を含めない場合は、ローカル向けと別のビルドコンテキストを使い、両方の `docker/certs/` に `mkcert-rootCA.pem` を置かずにビルドする。Keycloak のサーバー証明書と秘密鍵もそのコンテキストに置かない。`nscacert.pem` は現行 Dockerfile の必須入力で、このビルドでも信頼ストアに登録される。社内 CA を配布イメージから除く要件がある場合は、ビルド中の依存取得とランタイムの信頼設定を Dockerfile で分離する必要がある。

```powershell
.\start-docker.ps1 unified-prod-external-build
```

配布前に各最終イメージで `/tmp/build-certs/mkcert-rootCA.pem` と `/usr/local/share/ca-certificates/mkcert-rootCA.crt` が存在しないことを確認する。外部向けの実行設定には、外部 DB と実際の IdP の Issuer・各エンドポイント・検証鍵、公開 redirect URI／ACS、シークレットを環境に合わせて設定する。 [Docker セットアップ](../../DOCKER_SETUP.md)
