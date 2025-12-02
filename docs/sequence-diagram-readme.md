# TDD Skeleton Generator - シーケンス図

本ディレクトリには、プラグインの主要フローを示すシーケンス図が含まれています。

## 図一覧

| ファイル | 説明 |
|----------|------|
| `sequence-01-main-flow.mermaid` | メインフロー（`:TddGenerate` コマンド全体） |
| `sequence-02-analysis-flow.mermaid` | コード解析の詳細フロー |
| `sequence-03-generation-flow.mermaid` | スケルトン生成の詳細フロー |
| `sequence-04-preview-write-flow.mermaid` | プレビュー表示とファイル書き込みフロー |
| `sequence-05-initialization-flow.mermaid` | プラグイン初期化フロー |
| `sequence-06-extension-api-flow.mermaid` | 外部プラグインからの拡張APIフロー |

## 閲覧方法

### Neovim で閲覧

```vim
" Mermaid プレビュープラグインを使用
:MermaidPreview
```

### VS Code で閲覧

Mermaid Preview 拡張機能をインストールして `.mermaid` ファイルを開く。

### Web で閲覧

[Mermaid Live Editor](https://mermaid.live/) にコードを貼り付け。

### CLI で画像出力

```bash
# mermaid-cli をインストール
npm install -g @mermaid-js/mermaid-cli

# PNG に変換
mmdc -i sequence-01-main-flow.mermaid -o sequence-01-main-flow.png

# 全ファイルを一括変換
for f in *.mermaid; do mmdc -i "$f" -o "${f%.mermaid}.png"; done
```

## フロー概要

```
┌─────────────────────────────────────────────────────────────┐
│                    01: Main Flow                             │
│  ユーザーコマンド実行から完了までの全体像                      │
└─────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ 02: Analysis    │  │ 03: Generation  │  │ 04: Preview/    │
│ Flow            │  │ Flow            │  │ Write Flow      │
│                 │  │                 │  │                 │
│ Tree-sitter解析 │  │ テンプレート適用 │  │ 確認と書き込み   │
│ LSP連携         │  │ パス解決        │  │                 │
└─────────────────┘  └─────────────────┘  └─────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                 05: Initialization Flow                      │
│  プラグインセットアップ時の処理                               │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                 06: Extension API Flow                       │
│  外部プラグインからの言語追加・カスタマイズ                    │
└─────────────────────────────────────────────────────────────┘
```
