# Koe（声）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Built%20with-Rust-orange.svg)](https://www.rust-lang.org/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04-E95420.svg)](https://ubuntu.com/)

**日本語** | [English](README.en.md) | [Koeの紹介ページ](https://shuhei0866.github.io/koe/)

**Ubuntu で使える、日本語のための AI 音声入力・リアルタイム文字起こし。**

> 🎤 ホットキーを押して話す → リアルタイム文字起こし → AI が文章に整える → 今のアプリに入力される

![「ラストのデーモンで、ウェイランドのポータルまわりのエラー処理を見直して…」と話すと、Claude Code に「Rustのデーモンで、Waylandのポータル周りのエラー処理を見直して、テストも足しておいて。」と入力されるデモ](assets/demo.gif)

Mac や Windows には、話した内容を AI が読みやすい文章に整えてくれる音声入力ツールがいくつもあります。Ubuntu にはそれがありませんでした。Koe は、ローカルの Whisper（whisper.cpp）などによるリアルタイム文字起こしと AI の文章整形を組み合わせた、Ubuntu 向けの日本語音声入力アプリです。作者が毎日使っています。作った経緯や、GNOME Wayland で動かすための工夫は、Zenn の記事「[Ubuntuの日本語AI音声入力・リアルタイム文字起こしアプリを作った](https://zenn.dev/sal9000/articles/koe-ubuntu-voice-input)」に書きました。

- **Ubuntu 26.04（GNOME Wayland）で動く** — 標準のデスクトップポータルを使い、ショートカットも文字入力も Wayland でそのまま動きます
- **日本語が前提** — 標準の認識言語は日本語。日本語や複数行のテキストも、入力欄に崩れずに入ります
- **AI が文章に整える** — 認識の誤りを直し、句読点を補い、技術用語を正しい表記に直します（Claude / Ollama / ChatGPT）
- **使うほど賢くなる** — 直した用語や文脈を AI が覚え、次の認識と整形に活かします
- **全部ローカルでも動く** — whisper.cpp と、同じマシンで動かす Ollama（既定）なら、音声も文字起こし結果もマシンの外に出ません

## 最初の一文

Ubuntu 26.04 / GNOME（Wayland）/ x86_64 に初めて入れる場合の手順です。

1. **Koe を入れる。** [最新リリース](https://github.com/shuhei0866/koe/releases/latest)から `koe_…_amd64.deb` をダウンロードし、[.deb の手順](#deb-パッケージおすすめ)でインストールします。
2. **音声認識と文章の整形を準備する。** [Whisper のモデルをダウンロード](#モデルのダウンロード)します。文章の整形方法を選びます。
   - **Claude API** を使う場合は、[API キーの手順](#api-キー)で Anthropic のキーを設定します。音声認識はローカルで行い、認識した文章を Claude に送って整えます。
   - **ChatGPT** を使う場合は、`koe settings` の `Recognition` で `Whisper Local`、`AI` で `ChatGPT` を選びます。`Continue with ChatGPT` からブラウザで利用枠の使用を許可し、利用可能なモデルを選んで設定を閉じます。
   - **Ollama** を使う場合は、[Ollama をインストールして起動](https://docs.ollama.com/linux)し、使うモデルをダウンロードします（例: `ollama pull qwen2.5:3b`）。`koe settings` を開き、`AI Post-Processing Engine` を `Ollama` にして、そのモデルを選んで閉じます。音声認識も整形もローカルで行います。
3. **Koe を起動する。** デスクトップのロックを解除した状態で、端末から `koe` を実行します。表示されるダイアログでキーボードとクリップボードへのアクセスを許可し、音声入力のショートカットを登録します。
4. **テキストエディターに話してみる。** 空の文書にカーソルを置き、登録したキー（既定は右 Super）を押しながら「ラストで音声入力を試しています」と話して、キーを離します。文書に文章が入れば成功です。テキストエディターで試すときは GNOME Shell 拡張の有効化は不要です。

### 試用結果を一言で報告

[試せたこと・詰まったところを GitHub に報告する](https://github.com/shuhei0866/koe/issues/new?title=Koe+%E3%81%AE%E8%A9%A6%E7%94%A8%E5%A0%B1%E5%91%8A&body=Ubuntu+%E3%81%AE%E7%89%88+%2F+%E5%85%A5%E5%8A%9B%E5%85%88%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA+%2F+%E3%81%A7%E3%81%8D%E3%81%9F%E3%81%93%E3%81%A8%E3%80%81%E3%81%BE%E3%81%9F%E3%81%AF%E6%AD%A2%E3%81%BE%E3%81%A3%E3%81%9F%E7%AE%87%E6%89%80)から、Ubuntu の版と、分かれば入力先のアプリを添えて一行で教えてください。

- `Ubuntu 26.04 / テキストエディター / 一文が入りました`
- `Ubuntu 26.04 / テキストエディター / 録音の音は鳴りましたが、文字が入りません`

ログや録音がなくても報告できます。

## こんな使い方を想定しています

- **Claude Code やチャットに、声で指示を出す。** 長い依頼や背景説明をキーボードで打つより、話したほうが早い場面で
- **Slack やドキュメントに、整った文章を入れる。** 話し言葉のまま入るのではなく、句読点の入った書き言葉になって入ります
- **技術用語の多い話をそのまま入力する。** 「ラスト」→「Rust」、「ウブンツ」→「Ubuntu」のような直しを辞書と学習メモリで行います

## 機能

| 機能 | 内容 |
|---|---|
| 音声認識・文字起こし | whisper.cpp（ローカル、Vulkan で GPU 利用）か OpenAI の文字起こし API（`gpt-transcribe`） |
| AI による整形 | Claude API、Ollama（ローカル LLM）、ChatGPT 利用枠。認識の誤りの修正、句読点、辞書に沿った表記 |
| 学習メモリ | AI が用語や文脈を覚え、Whisper へのヒントと整形の両方に使う（Claude 使用時） |
| 用語辞書 | TOML で「誤認識 → 正しい表記」を宣言しておける |
| 無音の除去（VAD） | Silero VAD で無音を落とし、何も話していないのに「ご視聴ありがとうございました」と入力される現象を防ぐ |
| ライブ文字起こし | 録音中に、そこまでの認識結果をオーバーレイに表示（ローカル認識のみ） |
| ホットキー | 押している間だけ録音（プッシュ・トゥ・トーク）か、押すたびに開始/停止（トグル） |
| 入力 | アクティブなウィンドウに直接入力。Wayland では日本語・複数行をクリップボード経由で貼り付け |
| 履歴 | 認識結果と整形結果を保存し、設定画面から見返せる |
| 設定画面 | GTK4 / libadwaita の設定画面（`koe settings`）とトレイアイコン |
| 録音中の表示 | GNOME Shell 拡張で、入力先のフォーカスを奪わずに録音状態を表示 |
| 会議の文字起こし | PipeWire で会議を検出し、通知から開始。マイク（自分）とシステム音（相手）を分けて文字起こしし、AI エージェントがそのまま読める Markdown で保存 |

## 動作環境

- **Ubuntu 26.04 / GNOME（Wayland）/ x86_64** — 作者が毎日使っている、いちばん確かめられている環境です
- X11 セッションでも動きます。アクティブウィンドウの情報を AI に渡す機能は X11 のみです
- それ以外のディストリビューションやデスクトップ環境は、動くかもしれませんが確認していません

## インストール

### .deb パッケージ（おすすめ）

[Releases](https://github.com/shuhei0866/koe/releases) から最新の `koe_X.Y.Z-1_amd64.deb` をダウンロードして入れます。必要なライブラリも一緒に入ります。

```bash
sudo apt install ./koe_*_amd64.deb
```

desktop ファイル（Wayland でポータルが Koe を識別するのに使います）、systemd のユーザーユニット、辞書、GNOME Shell 拡張も入ります。設定ファイルは初回起動時に `~/.config/koe/config.toml` に作られます。消すときは `sudo apt remove koe` です（自分の設定・履歴・モデルは `~` に残ります）。

続けて「[モデルのダウンロード](#モデルのダウンロード)」へ進みます。

### ビルド済みバイナリ（tar.gz）

[Releases](https://github.com/shuhei0866/koe/releases) から最新の `koe-vX.Y.Z-linux-x86_64.tar.gz` をダウンロードして展開し、`koe` を `$PATH` の通った場所（例: `~/.local/bin/`）に置きます。設定ファイルは、リポジトリの `config.toml` を `~/.config/koe/config.toml` にコピーして使ってください。

Wayland では、デスクトップポータルが Koe を識別するために desktop ファイルが必要です。起動する前に、アーカイブを展開したディレクトリで次を実行してください。

```bash
desktop-file-install --dir="$HOME/.local/share/applications" \
  --set-key=Exec --set-value="$(command -v koe)" io.github.shuhei0866.koe.desktop
```

続けて「[モデルのダウンロード](#モデルのダウンロード)」へ進みます。

### ソースからビルド

```bash
sudo apt install -y libasound2-dev libclang-dev libxkbcommon-dev \
  libx11-dev libxi-dev libxext-dev libxtst-dev libxfixes-dev cmake \
  libgtk-4-dev libadwaita-1-dev libvulkan-dev glslc

cargo build --release

desktop-file-install --dir="$HOME/.local/share/applications" \
  --set-key=Exec --set-value="$(pwd)/target/release/koe" data/io.github.shuhei0866.koe.desktop
```

### モデルのダウンロード

Whisper のモデル（ローカル認識に使います）:

```bash
mkdir -p ~/.local/share/koe/models
wget -O ~/.local/share/koe/models/ggml-large-v3.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3.bin
```

VAD のモデル（推奨）。ないと、無音の録音から Whisper が話していない文を作ってしまうことがあります。モデルがなければ警告を出して、録音全体をそのまま認識します。

```bash
wget -O ~/.local/share/koe/models/ggml-silero-v5.1.2.bin \
  https://huggingface.co/ggml-org/whisper-vad/resolve/main/ggml-silero-v5.1.2.bin
```

### API キー

使うサービスの分だけ設定します。完全ローカル構成（whisper.cpp + Ollama）なら不要です。

おすすめは GNOME キーリングに入れる方法です。ターミナルから起動しても、systemd のユーザーユニットから自動起動しても読めます。コマンドを実行するとキーの入力を求められます。

```bash
secret-tool store --label "koe anthropic-api-key" service koe key anthropic-api-key   # AI の整形に Claude を使う場合
secret-tool store --label "koe openai-api-key" service koe key openai-api-key         # 音声認識に OpenAI API を使う場合
```

環境変数でも渡せます。ただしシェルで `export` した値は、ユーザーユニットから起動した Koe には届きません。ユーザーユニットで使う場合は、`~/.config/koe/env` に `ANTHROPIC_API_KEY=...` の形で書いてください（`chmod 600` 推奨）。

```bash
export ANTHROPIC_API_KEY="..."   # ターミナルから koe を起動する場合
export OPENAI_API_KEY="..."
```

## 初回起動（GNOME Wayland）

```bash
koe                    # .deb で入れた場合、ビルド済みバイナリを $PATH に置いた場合
./target/release/koe   # ソースからビルドした場合（リポジトリ直下で実行すると同梱の config.toml を使う）
```

.deb で入れた場合は、ログイン時に自動で起動するようにもできます（モデルをダウンロードしてから有効にしてください）。

```bash
systemctl --user enable --now koe
```

Koe は GNOME 標準のデスクトップポータル（GlobalShortcuts / RemoteDesktop / Clipboard）を使います。

1. 画面のロックを解除した状態で起動します
2. 「キーボードの操作」と「クリップボードへのアクセス」を許可します
3. 音声入力のショートカットを登録するダイアログで許可します

Koe が求めるのはキーボードとクリップボードだけで、画面やポインターへのアクセスは求めません。もともとクリップボードにあった内容を読むこともありません。許可はセッションごとなので、Koe を再起動するとまた聞かれます。許可を断ったり取り消したりした場合は、Koe を再起動するまで音声入力は止まります（ダイアログを繰り返し出したり、X11 の方式に切り替えたりはしません）。

### 使い方のコツ

- 話している間は、入力したい欄にフォーカスを置いたままにしてください
- 日本語と複数行のテキストはクリップボード経由で貼り付けます。貼り付け後、クリップボードの中身は認識結果に置き換わります
- 貼り付けのキーは、入力先に合わせて自動で切り替わります。ターミナル（Ptyxis、GNOME Terminal、Ghostty、kitty など）には Ctrl+Shift+V、それ以外のアプリには Ctrl+V を送ります。自動で切り替えるには、下の GNOME Shell 拡張が必要です。拡張がないときは Ctrl+V になります
- 一覧にないターミナルでは Ctrl+V が送られ、貼り付けられないことがあります。その場合は `ctrl_shift_v` に固定するか、Issue で教えてください
- どちらかに固定したい場合は、`config.toml` で指定します

```toml
[input]
wayland_paste_shortcut = "auto"   # 固定するなら "ctrl_v" か "ctrl_shift_v"
```

Wayland では、Koe 本体は入力先のウィンドウを調べられません。そのため、ターミナルかどうかの判定は GNOME Shell 拡張が行い、フォーカス中のアプリの種類（WM_CLASS）だけを Koe に伝えます。ウィンドウのタイトルは渡しません。アクティブウィンドウの情報を AI に渡す機能は、Wayland では使えません。また入力先のフォーカスを奪わないよう、Koe 自身のフローティング表示は出しません（音と履歴は使えます）。録音状態を画面に出したい場合は、次の GNOME Shell 拡張を入れてください。

### 録音中の表示（GNOME Shell 拡張）

GNOME Shell 50 向けの拡張を同梱しています。Koe が D-Bus で送る状態を受け取り、Shell の中にオーバーレイを描くので、入力先のフォーカスを奪いません。入力先がターミナルかどうかを判定して、貼り付けのキーを切り替えるのも、この拡張の役目です。

.deb で入れた場合は拡張もインストール済みです。一度ログアウトして入り直してから（GNOME の Wayland では、新しい拡張はログイン時に読み込まれます）、有効にします。

```bash
gnome-extensions enable koe-overlay@shuhei0866.github.io
```

ソースや tar.gz から入れた場合は、リポジトリの次のスクリプトで自分のホームに入れてから、ログアウトして入り直してください。外すときは `gnome-extensions uninstall koe-overlay@shuhei0866.github.io` です。

```bash
./gnome-extension/install.sh
```

## 会議の文字起こし（エージェント向け Markdown 保存）

![会議の自動検出通知から録音を開始し、トップバーの赤ピルをクリックして停止した直後に、保存された Markdown を Claude Code が読み取って決定事項とタスクを整理するデモ](assets/meeting-demo.gif)

Koe は通常の音声入力に加えて、PipeWire を使った会議の検出・2 系統文字起こし・Markdown 保存に対応しています。

1. **会議の自動検出と通知確認**: Zoom / Slack / Teams / Discord / Chrome / Firefox などがマイクを一定時間（既定 8 秒）使い続けると、デスクトップ通知（`[開始]` / `[今回は無視]`）を出します。勝手に録音は始めません。
2. **自分と相手を分離して逐次文字起こし**: `pw-record` でマイク（`自分`）とシステム音声モニター（`相手`）を別系統で受け取り、Silero VAD で発話区間を切り出して既存エンジン＋用語辞書で文字起こしします。生音声（WAV）はディスクに残しません。
3. **トップバーで録音中を確認・ワンクリック停止**: 録音中は GNOME Shell 拡張がトップバー右側に経過時間つきの赤ピル（`● 会議録音中 MM:SS`）を表示し、ピルをクリックするだけで停止できます。
4. **エージェントへすぐ渡せる Markdown を保存**: 会議終了後（自動検出時はストリーム終了から 20 秒後、手動時はピルクリックまたは `koe meeting stop` 時）に、YAML frontmatter（`schema: koe.meeting.v1`）付きの Markdown を `~/.local/share/koe/meetings/` へ保存します（`[meeting].output_dir` で Obsidian Vault 等へ変更可能）。

会議録音中は通常のホットキー音声入力を一時抑制します。録音中は GNOME のトップバーに赤い「● 会議録音中」表示が出て、これをクリックすると録音を停止して Markdown を保存します（`koe meeting stop` と同じ動作）。手動操作やエージェント連携には `koe meeting` サブコマンドを使えます。

```bash
koe meeting start --title "週次定例"   # 手動開始（トレイメニューからも可）
koe meeting status                     # 録音状況を確認
koe meeting stop                       # 停止して Markdown を保存
koe meeting list                       # 保存済みの会議一覧
koe meeting latest --path              # 最新の Markdown パスを出力（Claude Code / Codex 連携用）
```

## 設定（`~/.config/koe/config.toml`）

設定画面（`koe settings`）からも変更できます。

```toml
[recognition]
engine = "whisper_local"  # "whisper_local" | "openai_api"

[recognition.whisper_local]
model_path = "~/.local/share/koe/models/ggml-large-v3.bin"
language = "ja"
# GPU のメモリが足りないとき（ローカル LLM と同居など）は CPU に切り替えます。
# そのとき使う軽いモデル。未設定なら model_path を CPU で使います（遅い）
# cpu_model_path = "~/.local/share/koe/models/ggml-large-v3-turbo-q5_0.bin"

[recognition.openai_api]
api_key_env = "OPENAI_API_KEY"
language = "ja"
model = "gpt-transcribe"  # whisper-1 は 2027-02-26 に使えなくなります

[ai]
engine = "claude"  # "claude" | "ollama" | "chatgpt" | "acp"

[ai.claude]
api_key_env = "ANTHROPIC_API_KEY"
model = "claude-sonnet-5-5"

[ai.ollama]
host = "http://localhost:11434"
model = "qwen2.5:14b"

[hotkey]
mode = "push_to_talk"  # "push_to_talk" | "toggle"
key = "Super_R"

[dictionaries]
paths = ["dictionaries/default.toml"]

# 以下は省略可能（書いてある値が既定値）
[memory]
enabled = true
dir = "~/.local/share/koe/memory"

[history]
enabled = true
dir = "~/.local/share/koe/history"

[vad]
enabled = true
model_path = "~/.local/share/koe/models/ggml-silero-v5.1.2.bin"
threshold = 0.5       # 音声とみなす確率（0.0〜1.0）。雑音が残るなら上げる
min_speech_ms = 250   # これより短い音は雑音として捨てる
speech_pad_ms = 200   # 音声の前後に残す余白

[live]
enabled = true     # 録音中のライブ文字起こし（ローカル認識のみ）
interval_ms = 700  # ライブ文字起こしの間隔
```

録音開始の合図の音がマイクに入ることがあります。`[feedback] sound_enabled` が有効で VAD のモデルがあるときは、録音開始から 0.6 秒以内に終わる音を無視します（VAD がないときは除けません）。各録音のうちどれだけを音声として残したかは、ログの `VAD: kept` で確認できます。

ライブ文字起こしは、話の切れ目ごとにそこまでの録音（最大で直近 25 秒）を認識し直し、D-Bus の `LiveTranscript` シグナルで送ります。リクエストごとに課金される `openai_api` では使いません。録音を止めると、実行中のライブ認識を待ってから録音全体をもう一度認識し、その結果を入力します。

### Claude API の接続先を変える

社内の API ゲートウェイなどを経由させたいときは、`[ai.claude]` に `base_url` を書きます。Koe は `base_url` の後ろに `/v1/messages` を付けて送り、キーは `x-api-key` ヘッダで渡します。

```toml
[ai.claude]
base_url = "https://llm-gateway.example.com"  # → https://llm-gateway.example.com/v1/messages
```

キーを平文で送らないよう、`https` だけを受け付けます（`http` は localhost のみ）。

### Claude Code / Codex で整形する（ACP）

`engine = "acp"` にすると、Claude Code や Codex を [Agent Client Protocol](https://agentclientprotocol.com/)（ACP）で呼び出して整形します。それぞれのアカウントでログインして使うので、API キーは要りません。あらかじめ ACP のアダプタを入れ、エージェント本体に一度ログインしておきます。

```bash
npm install -g @agentclientprotocol/claude-agent-acp  # Claude Code（ログインは `claude`）
npm install -g @agentclientprotocol/codex-acp         # Codex（ログインは `codex login`）
```

```toml
[ai]
engine = "acp"

[ai.acp]
command = "claude-agent-acp"  # Codex なら "codex-acp"
# args = []                   # エージェントに渡す引数
# model = "claude-haiku-4-5"  # Claude Code に使わせるモデル（Codex では args や自身の設定で指定）
# timeout_secs = 60           # 1 回の整形の制限時間
# inherit_api_keys = false    # true で ANTHROPIC_API_KEY などをエージェントに渡す
```

設定画面では `AI` の `Claude Code / Codex (ACP)` を選び、`Agent command` にコマンド名を書きます。

- エージェントは koe の起動時に立ち上げて常駐させ、次の発話用のセッションを先に開いておきます。整形のたびに新しいセッションを使うので、前の発話の内容は次に持ち越しません。
- エージェントにはツールを一切使わせません。ファイル操作とターミナルを提供せず、Claude Code には組み込みツールと `~/.claude` などの設定（フック、プラグイン、CLAUDE.md）を読み込ませず、許可の求めはすべて拒否します。
- API を直接呼ぶ場合より、1 回あたりの待ち時間が長くなります。エージェントが起動していない、ログインしていない、制限時間内に答えない、といったときは、辞書適用済みの文字起こしをそのまま入力します。
- Claude Code は `ANTHROPIC_API_KEY` と `ANTHROPIC_AUTH_TOKEN` をサブスクリプションより優先し、そちらに課金します。そのため koe はこの 2 つをエージェントに渡しません（`CLAUDE_CODE_OAUTH_TOKEN` は渡します）。API キーで動かしたいときは `[ai.acp]` に `inherit_api_keys = true` を書きます。`claude` の `/login` で Console アカウントのキーを作ってログインしている場合は、そのキーに課金されます。
- Codex は、koe から使う限り `OPENAI_API_KEY` や `CODEX_API_KEY` を使わず、`codex login` で保存したログインで動きます。今のログインは `codex login status` で確認できます。
- 学習ツールは使えないため、ACP では用語の自動学習は行いません。メモの統合は行います。

## 用語辞書

`dictionaries/default.toml`:

```toml
[terms]
"ラスト" = "Rust"
"クロード" = "Claude"
"ウブンツ" = "Ubuntu"

[context_hints]
domain = "software development"
notes = "Prefer English for programming language and tool names"
```

`[terms]` は認識結果にそのまま適用される置き換えです。`[context_hints]` は AI に渡す補足で、分野や表記の方針を書いておけます。

## 学習メモリ

AI の整形に Claude を使っていると、Koe は覚えておく価値のある用語や文脈を AI に記録させます（`~/.local/share/koe/memory`）。覚えた用語は次の録音から Whisper へのヒントとして渡され、文脈は整形のときに使われます。記録が 50 件に達すると、AI が重複をまとめて整理します。

使いたくない場合は `[memory] enabled = false` にしてください。

## プライバシー

どのデータが外に出るかは、組み合わせ次第です。

| 構成 | 外部に送るもの | 手元に残るもの |
|---|---|---|
| **whisper.cpp + ChatGPT** | 辞書適用済みテキストと固定の整形指示（OpenAI へ） | 音声、ウィンドウ情報、辞書ファイル、学習メモ |
| **whisper.cpp + Ollama**（完全ローカル） | なし（Ollama を同じマシンで動かす場合。既定） | 音声、認識結果、ウィンドウ情報、すべての処理 |
| **OpenAI API + Ollama** | 音声と、学習した用語の一覧（OpenAI へ、文字起こしのため） | ウィンドウ情報、整形 |
| **whisper.cpp + Claude API** | 認識結果、用語辞書の内容、学習メモの内容（Anthropic へ）。X11 ではアクティブウィンドウのタイトル・アプリ名も送ります | 音声 |
| **OpenAI API + Claude API** | 音声と、学習した用語の一覧（OpenAI へ）。認識結果、用語辞書の内容、学習メモの内容、X11 ではウィンドウ情報（Anthropic へ） | — |
| **whisper.cpp + Claude Code / Codex（ACP）** | 認識結果、用語辞書の内容、学習メモの内容。X11 ではウィンドウ情報も（エージェントを通じて Anthropic または OpenAI へ） | 音声 |

ChatGPT の接続はアカウント・ワークスペースごとに GNOME Keyring に保存されます。切断は `AI` の `Disconnect` から行えます。利用枠に達したときは、使用量を確認してから `Resume formatting` で再開できます。整形を完了できない場合、Koe は辞書適用済みの文字起こしを貼り付けます。 [ChatGPT の使用量設定](https://chatgpt.com/settings/usage)

**Ollama の接続先について:** Ollama の接続先は設定で変えられます。別のマシンに向けた場合は、認識結果、用語辞書の内容、学習メモの内容、X11 ではウィンドウ情報が、そのマシンへ送られます。

**ウィンドウ情報について:** Claude API を使う場合、認識結果と一緒にアクティブウィンドウのタイトルとアプリ名を送ります（X11 のみ）。ウィンドウタイトルにはファイルパスや URL、メールの件名などが含まれることがあります。送りたくない場合は `koe --no-context` で起動するか、完全ローカル構成を使ってください。

## トラブルシューティング（GNOME Wayland）

デスクトップポータルは、アプリが話しかける `xdg-desktop-portal` と、ダイアログを出したりショートカットの押下を届けたりする GNOME 側の `xdg-desktop-portal-gnome` の2つで動いています。トラブルの多くは、この2つの足並みがずれることで起きます。

| 症状（`journalctl --user -u koe`） | 対処 |
|---|---|
| `Wayland voice input disconnected: ... reconnecting` が出て、予期しない許可ダイアログが出る | GNOME が Koe の入力セッションを閉じました。Koe が自分で再接続するので、ダイアログを許可してください |
| `Wayland voice shortcut ready` と出ているのに、キーを押しても反応しない | ポータルの2つのサービスをまとめて再起動し、そのあと Koe を再起動します（下記） |
| `Invalid state` や `Portal request didn't succeed with no information` | GNOME 側のサービスが落ちたか古い状態です。ポータルの2つのサービスを再起動し、そのあと Koe を再起動します |
| `Portal request was cancelled` / `gave up after ... reconnection attempts` | ダイアログを繰り返し出さないよう、Koe が再試行をやめました。Koe を再起動してください |

ポータルの2つのサービスをまとめて再起動し、Koe を再起動して、ダイアログを許可します。

```bash
systemctl --user restart xdg-desktop-portal-gnome xdg-desktop-portal
systemctl --user restart koe   # systemd のユーザーユニットで動かしている場合
```

ユーザーユニットを使っていない場合は、Koe を終了してから `koe` で起動し直してください。

`xdg-desktop-portal` だけを再起動しないでください。GNOME 側が古いほうにショートカットの押下を送り続けるため、登録は成功するのにキーの押下が Koe に届かなくなります。

キーの押下がどこで止まっているかは、音声入力のキーを押しながら両端を見ると分かります。

```bash
keyd monitor   # keyd でキーを割り当て直している場合のみ。割り当て後のキーが出ているか
dbus-monitor --session "type='signal',interface='org.freedesktop.portal.GlobalShortcuts'"   # GNOME が Activated を送っているか
```

GNOME が Koe 用に保存しているショートカットは `dconf dump /org/gnome/settings-daemon/global-shortcuts/` で確認できます。

## よくある質問

- **Ubuntu の Wayland（GNOME）で使えますか？** — 使えます。Ubuntu 26.04 の GNOME（Wayland）で、標準のデスクトップポータルを使って動きます。
- **ydotool や wtype の設定は必要ですか？** — Wayland では必要ありません。input グループへの追加も不要です。
- **オフラインで使えますか？** — 使えます。whisper.cpp と、同じマシンで動かす Ollama（既定）なら、音声もテキストもマシンの外に出ません。
- **ターミナルや Claude Code に入力できますか？** — できます。貼り付けのキーを入力先に合わせて切り替えます。
- **GPU がなくても使えますか？** — 使えます。CPU で認識します（軽いモデルを指定できます）。

ほかの質問は [よくある質問のページ](https://shuhei0866.github.io/koe/faq/)にまとめています。

## 仕組み

```
[ホットキー] → [録音 (cpal)] → [VAD (Silero)] → [音声認識] → [辞書の置き換え] → [AI による整形] → [入力]
                                                    ↑                                  ↑
                                          whisper.cpp / OpenAI                Claude / Ollama / ChatGPT
                                                                                       ↑
                                                                         [学習メモリ・ウィンドウ情報（対応エンジンのみ）]
```

処理の流れと状態遷移の図、モジュール構成は [英語版 README](README.en.md#processing-flow) にあります。

## 開発に参加する

[CONTRIBUTING.md](CONTRIBUTING.md) を読んでください。Issue や PR は日本語で大丈夫です。

## ライセンス

[MIT](LICENSE)
