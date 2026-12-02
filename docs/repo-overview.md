# リポジトリ概要

maru は、スクリーンショットに番号付きの注釈を付けて AI コーディングエージェントに渡すための Electron デスクトップアプリです（Electron + Vite + React + TypeScript）。

## ディレクトリ構成

| パス | 役割 |
|------|------|
| `src/main/` | Electron メインプロセス。ウィンドウ管理やクリップボード・画面キャプチャなど OS 連携 |
| `src/preload/` | preload スクリプト。メインと renderer の間の API を公開 |
| `src/renderer/` | UI（React）。`src/App.tsx` が本体、`index.html` / `main.tsx` がエントリ |
| `build/` | アプリアイコンなどのビルド用リソース |
| `scripts/` | ビルド補助スクリプト（`set-fuses.cjs`: Electron Fuses の設定） |
| `docs/` | ドキュメントと README 用画像（バナー・デモ） |
| `.github/` | GitHub Actions ワークフロー等 |

主要ファイル:

- `electron.vite.config.ts` — main / preload / renderer のビルド設定
- `package.json` — スクリプトと依存関係、electron-builder 設定
- `SPEC.md` — 仕様メモ
- `README.md` — 機能・インストール・使い方

## 起動方法

```bash
npm install     # 依存関係のインストール
npm run dev     # 開発モードで起動（electron-vite dev）
```

その他のコマンド:

| コマンド | 内容 |
|----------|------|
| `npm run build` | 型チェック（`tsc --noEmit`）後にビルド |
| `npm run preview` | ビルド結果をプレビュー起動 |
| `npm run dist` | macOS 向け dmg を `release/` に生成 |
