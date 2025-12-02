sequenceDiagram
    autonumber
    participant User as ユーザー (init.lua)
    participant Plugin as tdd-skeleton
    participant Config as Config Manager
    participant LangReg as Language Registry
    participant CSharp as C# Module
    participant Cmd as Command Registry
    participant Keymap as Keymap Manager
    participant TS as Tree-sitter

    User->>Plugin: require("tdd-skeleton").setup(opts)
    
    Note over Plugin: 設定のマージと検証
    Plugin->>Config: init(opts)
    Config->>Config: merge_with_defaults(opts)
    Config->>Config: validate_config()
    Config-->>Plugin: config
    
    Note over Plugin: 言語モジュールの登録
    Plugin->>LangReg: init()
    
    LangReg->>CSharp: require("tdd-skeleton.languages.csharp")
    CSharp-->>LangReg: module
    LangReg->>LangReg: register("csharp", module)
    
    Note over LangReg: 追加言語があれば同様に登録
    
    LangReg-->>Plugin: ok
    
    Note over Plugin: Tree-sitter パーサーの確認
    Plugin->>TS: check_parser_installed("c_sharp")
    TS-->>Plugin: installed?
    
    alt パーサー未インストール
        Plugin->>Plugin: warn("c_sharp parser not found")
    end
    
    Note over Plugin: コマンド登録
    Plugin->>Cmd: register_commands()
    Cmd->>Cmd: create_user_command("TddGenerate", ...)
    Cmd->>Cmd: create_user_command("TddGenerateAll", ...)
    Cmd->>Cmd: create_user_command("TddAnalyze", ...)
    Cmd->>Cmd: create_user_command("TddPreview", ...)
    Cmd->>Cmd: create_user_command("TddConfig", ...)
    Cmd-->>Plugin: ok
    
    Note over Plugin: キーマップ登録（設定で有効時）
    opt config.keymaps ~= false
        Plugin->>Keymap: setup_keymaps(config.keymaps)
        Keymap->>Keymap: set("n", "<leader>tg", ...)
        Keymap->>Keymap: set("n", "<leader>ta", ...)
        Keymap->>Keymap: set("n", "<leader>tp", ...)
        Keymap-->>Plugin: ok
    end
    
    Note over Plugin: オートコマンド登録
    Plugin->>Plugin: setup_autocmds()
    
    Plugin-->>User: setup complete
