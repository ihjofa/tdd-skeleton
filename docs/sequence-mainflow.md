sequenceDiagram
    autonumber
    participant User as ユーザー
    participant Cmd as Commands
    participant Analyzer as Analyzer
    participant TS as Tree-sitter
    participant Picker as Telescope Picker
    participant Preview as Preview Window
    participant Generator as Generator
    participant Template as Template Engine
    participant Resolver as Path Resolver
    participant FS as File System

    User->>Cmd: :TddGenerate 実行
    Cmd->>Analyzer: analyze(bufnr)
    Analyzer->>TS: parse(buffer_content)
    TS-->>Analyzer: AST
    Analyzer->>Analyzer: extract_unresolved_elements()
    Analyzer-->>Cmd: UnresolvedElement[]

    alt 未解決要素が存在する場合
        Cmd->>Picker: show(elements)
        Picker-->>User: 要素一覧を表示
        User->>Picker: 要素を選択
        Picker-->>Cmd: selected_elements[]

        loop 選択された各要素
            Cmd->>Generator: generate(element)
            Generator->>Template: render(element, context)
            Template-->>Generator: rendered_code
            Generator->>Resolver: resolve_path(element)
            Resolver-->>Generator: output_path
            Generator-->>Cmd: GeneratedFile
        end

        Cmd->>Preview: show(generated_files)
        Preview-->>User: プレビュー表示
        User->>Preview: 確認/承認

        Cmd->>FS: write_files(generated_files)
        FS-->>Cmd: success
        Cmd-->>User: 完了通知
    else 未解決要素が存在しない場合
        Cmd-->>User: "未解決要素は見つかりませんでした"
    end
