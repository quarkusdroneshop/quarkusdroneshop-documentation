# 原則4: Gateway の設計 (案)

2026-12-26 時点。リポジトリの定義を読んで書いた。同日、下の「順番」の 1 と 2 を行った (正しいトークンでの 200 は未確認)。

## 方針

Gateway を通すのは、**AI エージェントと外部の MCP クライアントのアクセスだけ**にする。
ドメインサービスの REST / GraphQL API (画面や他サービスからの呼び出し) は、対象にしない。

原則の文との関係: 原則4は「AI エージェントや外部の MCP クライアントからのアクセス」を対象にしているので、文は変えない。

## 対象の入口 (すべて DH)

| 入口 | 利用者 | 認証 (Keycloak realm) | 今の定義 |
|---|---|---|---|
| `agent-api.<apps>` → orchestrator | watcher、Developer Hub、外部の API クライアント | `ai-agent` | `openshift/agent-gateway.yaml` |
| `mcp.<apps>` → mcp-server | 外部の MCP クライアント | `ai-agent` | `openshift/mcp-gateway*.yaml` |

mcp-server は、自分ではトークンを検証しない。今の定義には Route が無いので、外に公開するときは必ず Gateway を通す。

## 直す点 (リポジトリ)

| # | 内容 | 理由 |
|---|---|---|
| 1 | `script/connectivitylink.sh deploy` から、ドメインサービスの HTTPRoute (`api-httproutes-*.yaml`) の適用を外す。`mcp-gateway.yaml` の `api-https` リスナーも外す | 対象外にする |
| 2 | `mcp.<domain>` のホスト名を apps ドメインの下にし、`agent` と同じように DNSRecord を作る | 今は `apps.` を落としたドメインを使うため、名前が解決できないと考えられる |
| 3 | 証明書 `mcp-gateway-tls` の用意を `agent` と同じ手順にする | 今は手で作る前提 |
| 4 | `mcp-gateway-ratelimit` は適用しない | ユーザー単位の条件は、RHCL 1.4.3 の不具合で接続が切れる ([記録](https://github.com/quarkusdroneshop/quarkusdroneshop-ansible/blob/master/docs/connectivity-link.md)) |

## 原則に対して残るもの

| 項目 | 状態 | 次の一手 |
|---|---|---|
| 認証 | 定義あり | 適用して、トークンなしが 401 になることを確かめる |
| 認可 | `admin` ロールの利用者だけを許可 (2026-12-26 適用) | ツールごとに分ける必要が出たら、条件を足す |
| レート制限 | 不具合で保留 | RHCL の更新後に再試行する |
| 監査ログ | 2026-12-26 適用。利用者つきの行は、正しいトークンでは未確認 | 利用者は Gateway がヘッダーで渡し、mcp-server が 1 呼び出し 1 行で出力する。拒否は Gateway のアクセスログに残る (利用者なし)。Istio のログの形式は変えない |
| 迂回 | orchestrator は従来の Route でも呼べる (orchestrator 自身が認証) | Console のブラウザが使うため残し、原則の現状に明記する |

`get_my_data_assets` は任意の所有者名を、`get_topic_sample_data` はトピックの中身を返す。外に公開する前に、認可を決めることを勧める。

## 順番

1. 上の 1〜3 を直す (手元)。
2. DH に mcp-server の Gateway を適用し、401 と 200 を確かめる。
3. 認可の条件を決めて、AuthPolicy に足す。
4. アクセスログを有効にする。
