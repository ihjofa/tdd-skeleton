# Neovim TDD Skeleton Generator 技術仕様書

**バージョン:** 1.0.0-draft  
**作成日:** 2025-12-02  
**開発形態:** 個人開発  

---

## 1. 概要

### 1.1 目的

Neovim TDD Skeleton Generator は、テスト駆動開発（TDD）のワークフローを効率化する Neovim プラグインである。テストコード内で参照されているが未実装のクラス・メソッド・名前空間を自動検出し、そのスケルトンコードを生成する。

### 1.2 解決する課題

TDD の Red-Green-Refactor サイクルにおいて、テストを先に書いた後に実装コードのひな形を手動で作成する作業は反復的かつ機械的である。本プラグインはこの作業を自動化し、開発者が本質的なロジックの実装に集中できる環境を提供する。

### 1.3 設計思想

- **シングルコマンド実行:** 1つのコマンドで解析から生成までを完結
- **コンテキスト維持:** 現在編集中のファイルから離れることなく操作を完了
- **拡張性優先:** 新しいプログラミング言語への対応を容易にするモジュラー設計
- **ユーザー主権:** テンプレートと出力先の完全なカスタマイズ性

---

## 2. 機能要件

### 2.1 コード解析機能

#### 2.1.1 解析対象

| 要素 | 説明 | 検出条件 |
|------|------|----------|
| クラス | 未定義のクラス参照 | インスタンス化・継承・型アノテーションで使用されているが定義が存在しない |
| メソッド | 未実装のメソッド呼び出し | 呼び出されているが対応するクラスに定義が存在しない |
| 名前空間 | 未定義の名前空間参照 | using/import 文で参照されているが解決できない |

#### 2.1.2 解析手法

- Tree-sitter を使用した構文解析
- LSP（Language Server Protocol）からの診断情報の活用（オプション）
- プロジェクト内の既存ファイルとのクロスリファレンス

#### 2.1.3 解析結果データ構造

```lua
---@class UnresolvedElement
---@field kind "class" | "method" | "namespace"
---@field name string
---@field location Location
---@field context Context
---@field inferred_signature? Signature

---@class Location
---@field file string
---@field line integer
---@field column integer

---@class Context
---@field parent_class? string
---@field namespace? string
---@field access_modifier? string

---@class Signature
---@field parameters Parameter[]
---@field return_type? string

---@class Parameter
---@field name string
---@field type? string
```

### 2.2 スケルトン生成機能

#### 2.2.1 生成対象

- クラス定義（コンストラクタを含む）
- メソッド定義（シグネチャと `NotImplementedException` または同等のスタブ）
- 名前空間/モジュール構造
- 必要な import/using 文

#### 2.2.2 生成モード

| モード | 説明 |
|--------|------|
| `single` | 選択した1つの要素のみ生成 |
| `all` | 検出されたすべての未実装要素を生成 |
| `interactive` | 対話的に生成対象を選択 |

#### 2.2.3 ファイル生成ルール

- 1クラス = 1ファイル を基本とする（言語設定で変更可能）
- 既存ファイルへの追記とマージはユーザー確認後に実行
- 生成前にプレビューを表示（設定で省略可能）

### 2.3 出力先指定機能

#### 2.3.1 指定方法

1. **設定ファイルによるデフォルト指定**
2. **コマンド引数による明示的指定**
3. **対話的ファイルピッカーによる選択**

#### 2.3.2 パス解決ルール

```lua
-- 優先順位（高い順）
1. コマンド引数で指定されたパス
2. 言語別設定の output_dir
3. プロジェクトルートからの相対パス推論
4. 現在のファイルと同一ディレクトリ
```

#### 2.3.3 パステンプレート変数

| 変数 | 説明 | 例 |
|------|------|-----|
| `{namespace}` | 名前空間をパスに変換 | `MyApp.Models` → `MyApp/Models` |
| `{class}` | クラス名 | `UserService` |
| `{project_root}` | プロジェクトルート | `/home/user/myproject` |
| `{src}` | ソースディレクトリ | `src` または `lib` |

### 2.4 テンプレートカスタマイズ機能

#### 2.4.1 テンプレートエンジン

- Lua ベースのテンプレート処理
- 条件分岐・ループのサポート
- ユーザー定義ヘルパー関数の登録

#### 2.4.2 テンプレート配置

```
~/.config/nvim/tdd-skeleton/
├── templates/
│   ├── csharp/
│   │   ├── class.lua
│   │   ├── method.lua
│   │   └── interface.lua
│   ├── typescript/
│   │   └── ...
│   └── _default/
│       └── ...
└── config.lua
```

### 2.5 多言語対応

#### 2.5.1 初期サポート言語

- C#（主要ターゲット）

#### 2.5.2 言語モジュール構成

各言語は独立したモジュールとして実装され、以下のインターフェースを満たす：

```lua
---@class LanguageModule
---@field name string
---@field file_extensions string[]
---@field parser Parser
---@field generator Generator
---@field templates table<string, Template>
```

---

## 3. 非機能要件

### 3.1 パフォーマンス

| 項目 | 要件 |
|------|------|
| 解析時間 | 1000行のファイルに対して 100ms 以内 |
| 生成時間 | 単一クラス生成で 50ms 以内 |
| メモリ使用量 | 解析時の追加メモリ 50MB 以下 |

### 3.2 信頼性

- 解析失敗時は明確なエラーメッセージを表示
- 部分的な成功を許容（一部の要素のみ生成成功）
- 生成されたコードは常に構文的に正しいことを保証

### 3.3 互換性

| 項目 | 要件 |
|------|------|
| Neovim バージョン | 0.9.0 以上 |
| 依存プラグイン | nvim-treesitter（必須） |
| オプション依存 | telescope.nvim, nvim-lspconfig |

### 3.4 保守性

- テスト駆動開発による実装
- モジュール間の疎結合
- 言語追加時に既存コードの変更が不要

---

## 4. アーキテクチャ設計

### 4.1 全体構成

```
┌─────────────────────────────────────────────────────────────┐
│                      User Interface                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Commands   │  │   Keymaps   │  │  Telescope Picker   │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
└─────────┼────────────────┼───────────────────┼──────────────┘
          │                │                   │
          └────────────────┼───────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                        Core Engine                           │
│  ┌─────────────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │    Analyzer     │  │  Generator   │  │ Template Engine│  │
│  │  ┌───────────┐  │  │              │  │                │  │
│  │  │TS Parser  │  │  │              │  │                │  │
│  │  └───────────┘  │  │              │  │                │  │
│  └────────┬────────┘  └───────┬──────┘  └───────┬────────┘  │
└───────────┼───────────────────┼─────────────────┼───────────┘
            │                   │                 │
            └───────────────────┼─────────────────┘
                                ▼
┌─────────────────────────────────────────────────────────────┐
│                    Language Modules                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   C# Module │  │  TS Module  │  │   Future Modules    │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 モジュール構成

```
lua/tdd-skeleton/
├── init.lua                 -- エントリーポイント
├── config.lua               -- 設定管理
├── core/
│   ├── analyzer.lua         -- コード解析エンジン
│   ├── generator.lua        -- スケルトン生成エンジン
│   ├── template.lua         -- テンプレートエンジン
│   └── resolver.lua         -- パス解決
├── languages/
│   ├── init.lua             -- 言語モジュールレジストリ
│   ├── csharp/
│   │   ├── init.lua
│   │   ├── parser.lua       -- C#用Tree-sitterクエリ
│   │   ├── generator.lua    -- C#用生成ロジック
│   │   └── templates/
│   │       ├── class.lua
│   │       └── method.lua
│   └── _base.lua            -- 言語モジュール基底クラス
├── ui/
│   ├── commands.lua         -- ユーザーコマンド定義
│   ├── picker.lua           -- Telescope連携
│   └── preview.lua          -- プレビュー表示
└── utils/
    ├── fs.lua               -- ファイルシステム操作
    ├── buffer.lua           -- バッファ操作
    └── logger.lua           -- ログ出力
```

### 4.3 データフロー

```
[Current Buffer]
       │
       ▼
┌──────────────┐
│   Analyzer   │──── Tree-sitter AST
└──────┬───────┘
       │ UnresolvedElement[]
       ▼
┌──────────────┐
│   Resolver   │──── Output path determination
└──────┬───────┘
       │ ResolvedElement[]
       ▼
┌──────────────┐
│  Generator   │──── Template + Context
└──────┬───────┘
       │ GeneratedFile[]
       ▼
┌──────────────┐
│  File Writer │──── Write to disk / buffer
└──────────────┘
```

### 4.4 言語モジュールインターフェース

```lua
---@class LanguageModule
local M = {}

--- モジュールメタ情報
M.name = "csharp"
M.display_name = "C#"
M.file_extensions = { "cs" }
M.tree_sitter_lang = "c_sharp"

--- 未解決要素を検出する
---@param bufnr integer
---@return UnresolvedElement[]
function M.analyze(bufnr) end

--- スケルトンコードを生成する
---@param element UnresolvedElement
---@param options GeneratorOptions
---@return string
function M.generate(element, options) end

--- デフォルト出力パスを推論する
---@param element UnresolvedElement
---@param project_root string
---@return string
function M.resolve_output_path(element, project_root) end

return M
```

---

## 5. ユーザーインターフェース

### 5.1 コマンド

| コマンド | 説明 | 引数 |
|----------|------|------|
| `:TddGenerate` | 未実装要素を検出し生成（対話モード） | `[path]` |
| `:TddGenerateAll` | すべての未実装要素を生成 | `[path]` |
| `:TddAnalyze` | 未実装要素の検出のみ（QuickFixリストに出力） | - |
| `:TddPreview` | 生成されるコードをプレビュー | - |
| `:TddConfig` | 設定を表示/編集 | `[key] [value]` |

### 5.2 デフォルトキーマップ

```lua
-- 推奨設定（ユーザーが任意に変更可能）
vim.keymap.set("n", "<leader>tg", "<cmd>TddGenerate<cr>", { desc = "Generate skeleton" })
vim.keymap.set("n", "<leader>ta", "<cmd>TddAnalyze<cr>", { desc = "Analyze unresolved" })
vim.keymap.set("n", "<leader>tp", "<cmd>TddPreview<cr>", { desc = "Preview skeleton" })
```

### 5.3 設定オプション

```lua
require("tdd-skeleton").setup({
  -- 一般設定
  auto_save = true,                    -- 生成後に自動保存
  confirm_before_write = true,         -- 書き込み前に確認
  open_generated_file = false,         -- 生成後にファイルを開く

  -- 出力設定
  output = {
    default_dir = nil,                 -- デフォルト出力ディレクトリ
    create_directories = true,         -- 必要なディレクトリを自動作成
    path_template = "{project_root}/src/{namespace}/{class}.cs",
  },

  -- 解析設定
  analyzer = {
    use_lsp_diagnostics = true,        -- LSP診断を活用
    ignore_patterns = {},              -- 無視するパターン
  },

  -- 言語別設定
  languages = {
    csharp = {
      enabled = true,
      namespace_style = "file_scoped", -- file_scoped | block
      output_dir = "src",
      templates_dir = nil,             -- カスタムテンプレートディレクトリ
    },
  },

  -- UI設定
  ui = {
    picker = "telescope",              -- telescope | native
    preview_split = "vertical",        -- vertical | horizontal | float
    icons = {
      class = "",
      method = "",
      namespace = "",
    },
  },
})
```

### 5.4 対話的ワークフロー

```
1. ユーザーが :TddGenerate を実行

2. Telescope ピッカーが開き、検出された未実装要素を表示
   ┌────────────────────────────────────────────┐
   │ TDD Skeleton Generator                      │
   ├────────────────────────────────────────────┤
   │ >  UserService (class)                     │
   │    UserService.GetById (method)            │
   │    UserService.Create (method)             │
   │    IUserRepository (interface)             │
   └────────────────────────────────────────────┘

3. ユーザーが要素を選択（複数選択可能）

4. プレビューウィンドウに生成されるコードを表示
   ┌────────────────────────────────────────────┐
   │ Preview: UserService.cs                     │
   ├────────────────────────────────────────────┤
   │ namespace MyApp.Services;                   │
   │                                             │
   │ public class UserService                    │
   │ {                                           │
   │     public User GetById(int id)             │
   │     {                                       │
   │         throw new NotImplementedException();│
   │     }                                       │
   │ }                                           │
   └────────────────────────────────────────────┘

5. 確認後、ファイルを生成
```

---

## 6. テンプレート仕様

### 6.1 テンプレート構文

テンプレートは Lua テーブルとして定義され、プレースホルダーは `${...}` 形式で記述する。

```lua
-- templates/csharp/class.lua
return {
  -- テンプレートメタ情報
  name = "class",
  description = "C# class template",

  -- テンプレート本体
  content = [[
${namespace_declaration}

${access_modifier} class ${class_name}${base_class}
{
${members}
}
]],

  -- プレースホルダー変換関数
  transform = function(context)
    return {
      namespace_declaration = context.namespace
        and ("namespace " .. context.namespace .. ";")
        or "",
      access_modifier = context.access_modifier or "public",
      class_name = context.name,
      base_class = context.base_class
        and (" : " .. context.base_class)
        or "",
      members = context.members or "",
    }
  end,
}
```

### 6.2 利用可能なコンテキスト変数

| 変数 | 型 | 説明 |
|------|-----|------|
| `name` | string | 要素名 |
| `namespace` | string? | 名前空間 |
| `access_modifier` | string? | アクセス修飾子 |
| `base_class` | string? | 基底クラス |
| `interfaces` | string[]? | 実装インターフェース |
| `parameters` | Parameter[]? | メソッドパラメータ |
| `return_type` | string? | 戻り値の型 |
| `is_async` | boolean? | 非同期メソッドかどうか |
| `is_static` | boolean? | 静的メンバーかどうか |

### 6.3 ヘルパー関数

```lua
-- テンプレート内で使用可能なヘルパー
local helpers = {
  -- パスカルケースに変換
  pascal_case = function(str) end,

  -- キャメルケースに変換
  camel_case = function(str) end,

  -- インデントを適用
  indent = function(str, level) end,

  -- パラメータリストを文字列化
  format_parameters = function(params) end,

  -- 現在日時
  now = function(format) end,
}
```

### 6.4 デフォルトテンプレート（C#）

#### クラステンプレート

```lua
return {
  name = "class",
  content = [[
namespace ${namespace};

public class ${class_name}
{
    public ${class_name}()
    {
    }
}
]],
}
```

#### メソッドテンプレート

```lua
return {
  name = "method",
  content = [[
    ${access_modifier}${static}${async}${return_type} ${method_name}(${parameters})
    {
        throw new NotImplementedException();
    }
]],
}
```

---

## 7. 対応言語と拡張性

### 7.1 言語サポートマトリクス

| 言語 | サポート状況 | Tree-sitter | 備考 |
|------|-------------|-------------|------|
| C# | 初期サポート | c_sharp | 主要ターゲット |
| TypeScript | 計画中 | typescript | 将来対応予定 |
| Go | 計画中 | go | 将来対応予定 |
| Rust | 計画中 | rust | 将来対応予定 |
| Python | 計画中 | python | 将来対応予定 |

### 7.2 新言語追加手順

1. **言語モジュールの作成**

```lua
-- lua/tdd-skeleton/languages/newlang/init.lua
local M = require("tdd-skeleton.languages._base"):extend()

M.name = "newlang"
M.file_extensions = { "nl" }
M.tree_sitter_lang = "newlang"

function M:analyze(bufnr)
  -- Tree-sitter クエリで未解決要素を検出
end

function M:generate(element, options)
  -- テンプレートを使用してコードを生成
end

return M
```

2. **Tree-sitter クエリの定義**

```scheme
;; queries/newlang/unresolved.scm
(call_expression
  function: (identifier) @method_name
  (#not-defined? @method_name))
```

3. **テンプレートの作成**

```
templates/newlang/
├── class.lua
├── method.lua
└── function.lua
```

4. **モジュール登録**

```lua
-- lua/tdd-skeleton/languages/init.lua に追加
M.register("newlang", require("tdd-skeleton.languages.newlang"))
```

### 7.3 プラグインによる拡張

サードパーティによる言語サポート追加を可能にするAPI：

```lua
local tdd = require("tdd-skeleton")

-- 外部プラグインから言語モジュールを登録
tdd.register_language({
  name = "custom_lang",
  file_extensions = { "cl" },
  -- ... モジュール実装
})

-- カスタムテンプレートの登録
tdd.register_template("csharp", "record", {
  content = [[...]],
})

-- カスタムリゾルバの登録
tdd.register_resolver("csharp", function(element, project_root)
  -- カスタムパス解決ロジック
end)
```

---

## 8. 将来の拡張案

### 8.1 短期計画（v1.x）

| 機能 | 優先度 | 説明 |
|------|--------|------|
| TypeScript サポート | 高 | フロントエンド開発への対応 |
| LSP 連携強化 | 高 | 診断情報からの自動検出 |
| テストファイル生成 | 中 | 実装ファイルから対応するテストファイルを生成 |
| ドキュメントコメント | 中 | XML Doc / JSDoc の自動生成 |

### 8.2 中期計画（v2.x）

| 機能 | 説明 |
|------|------|
| インターフェース抽出 | 既存クラスからインターフェースを抽出 |
| リファクタリング連携 | Rename/Move 時のテンプレート再適用 |
| プロジェクトテンプレート | 言語/フレームワーク別のプリセット |
| CI 連携 | コミット前の未実装チェック |

### 8.3 長期ビジョン

- **AI 支援生成:** LLM を活用した実装候補の提案
- **マルチカーソル編集:** 複数の未実装箇所の同時編集
- **ビジュアルモード:** 依存関係グラフの可視化
- **他エディタ対応:** VS Code 拡張としての移植

---

## 付録

### A. 用語集

| 用語 | 定義 |
|------|------|
| スケルトンコード | メソッドシグネチャと最小限の実装（例外スロー）のみを含むコード |
| 未解決要素 | 参照されているが定義が見つからないクラス・メソッド・名前空間 |
| プロジェクトルート | `.git` ディレクトリまたは設定ファイルが存在するディレクトリ |

### B. 参考リンク

- [Tree-sitter](https://tree-sitter.github.io/tree-sitter/)
- [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)
- [Neovim Lua API](https://neovim.io/doc/user/lua.html)
- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)

---

*本仕様書は開発の進行に伴い更新される。*
