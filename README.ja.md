# Mongoose - 組込みウェブサーバー / 組込みネットワークライブラリ

[![ライセンス: GPLv2/商用](https://img.shields.io/badge/License-GPLv2%20or%20Commercial-green.svg)](https://opensource.org/licenses/gpl-2.0.php)
[![ビルドステータス]( https://github.com/cesanta/mongoose/workflows/build/badge.svg)](https://github.com/cesanta/mongoose/actions)
[![コードカバレッジ](https://codecov.io/gh/cesanta/mongoose/branch/master/graph/badge.svg)](https://codecov.io/gh/cesanta/mongoose)
[![ファジングステータス](https://oss-fuzz-build-logs.storage.googleapis.com/badges/mongoose.svg)](https://bugs.chromium.org/p/oss-fuzz/issues/list?sort=-opened&can=1&q=proj:mongoose)
[![Gurubase](https://img.shields.io/badge/Gurubase-Ask%20Mongoose%20Guru-006BFF)](https://gurubase.io/g/mongoose)

Mongooseは、C/C++用のネットワークライブラリです。TCP、UDP、HTTP、WebSocket、MQTT、およびその他のプロトコルのためのイベント駆動型のノンブロッキングAPIを提供します。デバイスを接続し、オンラインにするために設計されています。2004年から市場に出ており、数多くのオープンソースおよび商用製品で使用されており、国際宇宙ステーションでも実行されています！Mongooseは、組込みネットワークプログラミングを高速、堅牢、かつ容易にします。特徴は次のとおりです。

- クロスプラットフォーム:
  - Linux/UNIX, MacOS, Windows, Androidで動作
  - ST, NXP, ESP32, Nordic, TI, Microchip, Infineon, Renesasなどのチップで動作
  - 一度コードを書けば、どこでも動作
  - 企業全体のネットワークインフラストラクチャコードの統一に最適
- 組込みプロトコル: プレーンTCP/UDP, SNTP, HTTP, MQTT, Websocketなど
- 非同期DNSリゾルバ
- 小さな静的および実行時フットプリント
- ソースコードはISO CおよびISO C++準拠
- 統合が容易: [mongoose.c](https://raw.githubusercontent.com/cesanta/mongoose/master/mongoose.c)と[mongoose.h](https://raw.githubusercontent.com/cesanta/mongoose/master/mongoose.h)ファイルをソースツリーにコピーするだけ
- ベアメタルまたはRTOSシステム用のドライバを備えた組込みTCP/IPスタック
  - 利用可能なドライバ: STM32F, STM32H; NXP RT1xxx; TI TM4C; Microchip SAME54; Wiznet W5500
  - ベアメタルのST Nucleoボード上の完全なWebデバイスダッシュボードはわずか6ファイル
  - 比較として、CubeIDEで生成されたHTTPの例は400以上のファイル
- 既存のTCP/IPスタック（lwIP、Zephyr、Azureなど）上で実行可能
- 組込みTLS 1.3 ECCスタック。mbedTLS、OpenSSLなどの外部TLSライブラリも使用可能
- ネットワーキングを実装するために他のソフトウェアに依存しない
- STM32 H5, STM32 H7用の組込みファームウェアアップデート

完全なドキュメント、ビデオ、ケーススタディなどについては、https://mongoose.ws/ をご覧ください。

## 使用例

以下は、APIがいかにシンプルで、アプリケーションの作成がどれほど簡単かを示す簡単なスニペットです。

ディレクトリを提供する簡単なWebサーバーを作成します。HTTPサーバーの動作は、そのイベントハンドラ関数によって指定されます。

```c
#include "mongoose.h"   // ビルドするには、cc main.c mongoose.c を実行

// HTTPサーバーのイベントハンドラ関数
void ev_handler(struct mg_connection *c, int ev, void *ev_data) {
  if (ev == MG_EV_HTTP_MSG) {
    struct mg_http_message *hm = (struct mg_http_message *) ev_data;
    struct mg_http_serve_opts opts = { .root_dir = "./web_root/" };
    mg_http_serve_dir(c, hm, &opts);
  }
}

int main(void) {
  struct mg_mgr mgr;  // イベントマネージャを宣言
  mg_mgr_init(&mgr);  // イベントマネージャを初期化
  mg_http_listen(&mgr, "http://0.0.0.0:8000", ev_handler, NULL);  // リスナーをセットアップ
  for (;;) {          // 無限イベントループを実行
    mg_mgr_poll(&mgr, 1000);
  }
  return 0;
}
```

現在時刻を返すREST APIを実装するHTTPサーバー。JSONフォーマット:
```c
static void ev_handler(struct mg_connection *c, int ev, void *ev_data) {
  if (ev == MG_EV_HTTP_MSG) {
    struct mg_http_message *hm = (struct mg_http_message *) ev_data;
    if (mg_match(hm->uri, mg_str("/api/time/get"), NULL)) {
      mg_http_reply(c, 200, "", "{%m:%lu}\n", MG_ESC("time"), time(NULL));
    } else {
      mg_http_reply(c, 500, "", "{%m:%m}\n", MG_ESC("error"), MG_ESC("Unsupported URI"));
    }
  }
}
```

トピック `device1/rx` をサブスクライブし、受信メッセージを `device1/tx` にエコーするMQTTクライアント:

```c
#include "mongoose.h"

static const char *s_mqtt_url = "mqtt://broker.hivemq.com:1883";
static struct mg_connection *s_mqtt_conn = NULL;

// MQTT接続イベントハンドラ関数
static void ev_handler(struct mg_connection *c, int ev, void *ev_data) {
  if (ev == MG_EV_OPEN) {
    MG_INFO(("%lu created, connecting to %s ...", c->id, s_mqtt_url));
  } else if (ev == MG_EV_MQTT_OPEN) {
    struct mg_mqtt_opts opts = {.qos = 1, .topic = mg_str("device1/rx")};
    mg_mqtt_sub(c, &opts);
    MG_INFO(("%lu connected, subscribing to %s", c->id, opts.topic.buf));
  } else if (ev == MG_EV_MQTT_MSG) {
    char response[100];
    struct mg_mqtt_message *mm = (struct mg_mqtt_message *) ev_data;
    struct mg_mqtt_opts opts = {.qos = 1, .topic = mg_str("device1/tx")};
    mg_snprintf(response, sizeof(response), "Received [%.*s] / [%.*s]",
                mm->topic.len, mm->topic.buf, mm->data.len, mm->data.buf);
    opts.message = mg_str(response);
    mg_mqtt_pub(c, &opts);
  } else if (ev == MG_EV_CLOSE) {
    MG_INFO(("%u closing", c->id));
    s_mqtt_conn = NULL;
  }
}

// 再接続タイマー関数。切断された場合は、再度再接続します
static void timer_fn(void *arg) {
  struct mg_mgr *mgr = (struct mg_mgr *) arg;
  if (s_mqtt_conn == NULL) {
    struct mg_mqtt_opts opts = {.clean = true};
    s_mqtt_conn = mg_mqtt_connect(mgr, s_mqtt_url, &opts, ev_handler, NULL);
  }
}

int main() {
  struct mg_mgr mgr;  // Mongooseイベントマネージャ。すべての接続を保持
  mg_mgr_init(&mgr);  // イベントマネージャを初期化
  mg_timer_add(&mgr, 3000, MG_TIMER_REPEAT | MG_TIMER_RUN_NOW, timer_fn, &mgr);
  for (;;) {
    mg_mgr_poll(&mgr, 1000);  // 無限イベントループ
  }
  return 0;
}
```

## 商用利用
- Mongooseは、シーメンス、シュナイダーエレクトリック、ブロードコム、ボッシュ、グーグル、サムスン、クアルコム、キャタピラーなどのFortune500企業から中小企業まで、何百もの企業で使用されています
- デバイス上のWeb UIインターフェースの実装、RESTful APIサービス、テレメトリデータ交換、製品のリモートコントロール、リモートソフトウェアアップデート、リモートモニタリングなど、さまざまなビジネスニーズを解決するために使用されます
- 世界中の生産環境で数億台のデバイスに展開されています
- [シュナイダーエレクトリック](https://mongoose.ws/case-studies/schneider-electric/)（産業オートメーション）、[ブロードコム](https://mongoose.ws/case-studies/broadcom/)（半導体）、[ピルツ](https://mongoose.ws/case-studies/pilz/)（産業オートメーション）など、尊敬されるお客様からの[ケーススタディ](https://mongoose.ws/case-studies/)をご覧ください
- 商用製品にMongooseを統合したエンジニアからの[お客様の声](https://mongoose.ws/testimonials/)をご覧ください
- [評価および商用ライセンス](https://mongoose.ws/licensing/)、[サポート](https://mongoose.ws/support/)、コンサルティング、[統合サービス](https://mongoose.ws/integration/)を提供しています - [お問い合わせ](https://mongoose.ws/contact/)ください


## セキュリティ

私たちはセキュリティを真剣に考えています:
1. Mongooseリポジトリは、[GitHubによる継続的インテグレーションテスト](https://github.com/cesanta/mongoose/actions)を実行しており、リポジトリへのすべてのコミットで数百の単体テストを実行します。
  私たちの[単体テスト](https://github.com/cesanta/mongoose/tree/master/test)は、最新のアドレスサニタイザー技術で構築されており、セキュリティの脆弱性を早期に発見するのに役立ちます
2. Mongooseリポジトリは、Googleの[oss-fuzz継続的ファザー](https://bugs.chromium.org/p/oss-fuzz/issues/list?sort=-opened&can=1&q=proj:mongoose)に統合されており、潜在的な脆弱性を継続的にスキャンします
3.  [Cisco Talos](https://www.cisco.com/c/en/us/products/security/talos.html)、[Microsoft Security Response Center](https://www.microsoft.com/en-us/msrc)、[MITRE Corporation](https://www.mitre.org/)、[Compass Security](https://www.compass-security.com/en/)などの独立したセキュリティグループから定期的な脆弱性レポートを受け取ります。
  脆弱性が発見された場合、業界のベストプラクティスに従って行動します。公開を保留し、ソフトウェアを修正し、適切なサブスクリプションを持つすべてのお客様に通知します
4. お客様の一部（たとえばNASA）は、特定のセキュリティ要件を持ち、独立したセキュリティ監査を実行しており、その結果、問題が発生した場合は（3）と同様に対応します。


## 貢献

貢献を歓迎します！以下のガイドラインに従ってください:

- [Cesanta CLA](https://cesanta.com/cla.html)に署名し、GitHubプルリクエストを送信してください
- PRにはコミットが1つだけで、1つの問題のみを扱うようにしてください
