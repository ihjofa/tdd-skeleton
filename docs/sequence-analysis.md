sequenceDiagram
    autonumber
    participant Cmd as Commands
    participant Analyzer as Analyzer
    participant LangReg as Language Registry
    participant LangMod as Language Module
    participant TS as Tree-sitter
    participant LSP as LSP Client
    participant Project as Project Scanner

    Cmd->>Analyzer: analyze(bufnr)
    
    Note over Analyzer: バッファの言語を判定
    Analyzer->>LangReg: get_module(filetype)
    LangReg-->>Analyzer: LanguageModule

    alt 対応言語モジュールが存在
        Analyzer->>LangMod: analyze(bufnr)
        
        Note over LangMod: Tree-sitter による構文解析
        LangMod->>TS: get_parser(bufnr, lang)
        TS-->>LangMod: parser
        LangMod->>TS: parse()
        TS-->>LangMod: tree (AST)
        
        LangMod->>TS: query(unresolved_elements_query)
        TS-->>LangMod: captures[]
        
        Note over LangMod: 検出された参照を収集
        loop 各キャプチャ
            LangMod->>LangMod: extract_element_info(capture)
        end
        
        opt LSP診断を活用（設定で有効時）
            LangMod->>LSP: get_diagnostics(bufnr)
            LSP-->>LangMod: diagnostics[]
            LangMod->>LangMod: filter_unresolved_diagnostics()
            LangMod->>LangMod: merge_with_ts_results()
        end
        
        Note over LangMod: プロジェクト内の既存定義をチェック
        LangMod->>Project: scan_definitions(project_root)
        Project-->>LangMod: existing_definitions[]
        
        LangMod->>LangMod: filter_already_defined(elements, existing)
        
        LangMod-->>Analyzer: UnresolvedElement[]
        Analyzer-->>Cmd: UnresolvedElement[]
    else 対応言語モジュールが存在しない
        Analyzer-->>Cmd: Error("Unsupported language")
    end
