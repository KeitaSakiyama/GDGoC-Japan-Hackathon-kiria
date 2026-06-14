# Google Developer Groups on Campus Japan Hackation - kiria

ハッカソンチーム: kiria

Google Cloud Vertex AI（Lyria）と Gemini を使った **Co-Creation Music Generator** です。ユーザーが 5 段階の自由記述に答えるたびに類似音声を検索し、最後に Lyria で最終曲を 1 本生成します。

## 構成

```text
.
├── backend   # Go API サーバー、バッチ CLI、SQLite
└── frontend  # React + TypeScript (Vite)
```

## 技術スタック

| 領域 | 技術 |
| --- | --- |
| フロントエンド | React, TypeScript, Vite |
| バックエンド | Go 1.26, SQLite (`modernc.org/sqlite`) |
| 埋め込み・翻訳 | Gemini (`gemini-embedding-2-preview`, `gemini-2.5-flash`) |
| 音楽生成 | Vertex AI Lyria (`lyria-002`) |

## 前提

- Go 1.26 以上
- Node.js / npm
- Gemini API キー（テキスト検索・埋め込みに必須）
- Google Cloud プロジェクトと認証情報（音楽生成に必要）
  - `gcloud auth application-default login` でも可

## クイックスタート

### 1. 依存関係を入れる

```bash
cd frontend && npm install
```

### 2. 環境変数を設定する

`backend/.env.example` をコピーして `backend/.env` を作成し、値を埋めます。

```bash
cp backend/.env.example backend/.env
```

| 変数 | 必須 | 説明 |
| --- | --- | --- |
| `GEMINI_API_KEY` | はい | テキスト埋め込み・プロンプト翻訳に使用 |
| `GOOGLE_CLOUD_PROJECT` | 音楽生成時 | Vertex AI のプロジェクト ID |
| `GOOGLE_APPLICATION_CREDENTIALS` | 音楽生成時 | サービスアカウント JSON のパス |
| `VERTEX_AI_LOCATION` | いいえ | 既定値 `us-central1` |
| `VERTEX_LYRIA_MODEL` | いいえ | 既定値 `lyria-002` |
| `GEMINI_EMBED_MODEL` | いいえ | 既定値 `gemini-embedding-2-preview` |
| `GEMINI_TEXT_MODEL` | いいえ | 既定値 `gemini-2.5-flash` |

`GEMINI_API_KEY` が未設定の場合、バックエンドは起動しません。音楽生成は Vertex AI の設定が揃っていない場合、検索 API のみ有効になります。

### 3. 検索用ライブラリを用意する

UI の類似検索を動かすには、事前に音声ライブラリを SQLite に登録する必要があります。
音声ファイルを `backend/data/all_datas_shuffle` に配置してから次を実行します。

```bash
cd backend
RESET_DB=1 ./scripts/index_audio_library.sh
```

初回以外や未登録分だけ続行する場合は `RESET_DB=1` を外して再実行します。

### 4. 起動する

ルートでフロントエンドとバックエンドを同時に起動します。

```bash
make dev
```

個別に起動する場合:

```bash
make dev-backend   # http://localhost:8080
make dev-frontend  # http://localhost:5173
```

- フロントエンド: `http://localhost:5173`
- バックエンド: `http://localhost:8080/api/health`
- Vite の開発プロキシ経由で `/api` は Go に転送されます

## 機能

- 5 段階の質問フロー（自由記述 → 類似音声候補の再生・選択）
- テキスト埋め込みによる音声類似検索（`POST /api/search/text`）
- Lyria による音楽生成と、選択済み音源群との類似度による最終 1 本の選定（`POST /api/music/generate`）
- 保存済み音声の配信（`GET /api/audio/{id}`、`GET /api/generated/{filename}`）

## API

### `GET /api/health`

稼働状態と利用中モデルを返します。

### `POST /api/search/text`

テキストから類似音声を検索します。

```json
{
  "text": "夜の帰り道に合う、切ないシンセ",
  "limit": 5
}
```

### `POST /api/music/generate`

Lyria で音楽を生成します。`selectedAudioIds` を渡すと、複数クリップを生成して各クリップを埋め込み化し、選択済み音源群との平均類似度が最も高い 1 本を返します。

```json
{
  "prompt": "An energetic electronic dance track with a fast tempo and bright synths.",
  "negativePrompt": "vocals, slow tempo",
  "sampleCount": 4,
  "selectedAudioIds": [12, 18, 31, 42, 57]
}
```

レスポンスには保存済み WAV の URL（`/api/generated/...`）が含まれます。埋め込み生成にも成功した場合は検索用の `/api/audio/{id}` も返ります。

### `GET /api/audio/{id}`

DB 登録済み音声ファイルを返します。

### `GET /api/generated/{filename}`

生成済み音声ファイルを返します。

## データ準備（詳細）

### 既存ライブラリ 1000 曲の事前埋め込み

`backend/data/all_datas_shuffle` を別データに置き換えた場合:

```bash
cd backend
RESET_DB=1 ./scripts/index_audio_library.sh
```

このスクリプトは以下を行います。

- 既定で `backend/data/all_datas_shuffle` を走査
- `RESET_DB=1` のとき `backend/data/kiria.db` を削除して作り直し
- 各曲の埋め込みを Gemini で生成
- 音源ファイルは `data/audio` へコピーせず、`data/all_datas_shuffle/...` をそのまま参照して DB 登録
- 途中で失敗した場合は `./scripts/index_audio_library.sh` を再実行すると未登録分だけ続行

個別に実行する場合:

```bash
cd backend
go run ./cmd/indexer -reference -skip-existing ./data/all_datas_shuffle
```

### バッチで音楽を一括生成する

100 曲まとめて生成する CLI です。

```bash
cd backend
go run ./cmd/lyriabatch
```

件数・バッチサイズ・並列数を変更する場合:

```bash
cd backend
go run ./cmd/lyriabatch -count 100 -prompt-batch-size 10 -parallel 10
```

処理の流れ:

- プロンプトは Gemini `gemini-2.5-flash` API で 10 件ずつ生成
- 音楽は Vertex AI の `lyria-002` で既定 10 並列で生成
- 音声ファイルは `backend/data/audio` に保存
- 生成した音声は Gemini `gemini-embedding-2-preview` で埋め込み化し、`backend/data/kiria.db` に保存
- 生成に使ったタイトル、プロンプト、保存先は `backend/data/lyria-batch-<timestamp>.json` に保存

## 関連ドキュメント

- SQLite スキーマ: `backend/docs/sqlite.md`
