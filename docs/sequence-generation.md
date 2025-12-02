sequenceDiagram
    autonumber
    participant Cmd as Commands
    participant Gen as Generator
    participant LangMod as Language Module
    participant Resolver as Path Resolver
    participant Template as Template Engine
    participant Config as Config Manager
    participant FS as File System

    Cmd->>Gen: generate(selected_elements[], options)
    
    loop 各 UnresolvedElement
        Note over Gen: 出力パスの解決
        Gen->>Resolver: resolve_output_path(element)
        Resolver->>Config: get_output_settings(lang)
        Config-->>Resolver: output_config
        
        alt コマンド引数でパス指定あり
            Resolver->>Resolver: use_explicit_path()
        else 言語別設定あり
            Resolver->>Resolver: apply_path_template(config.path_template)
        else デフォルト
            Resolver->>LangMod: infer_path(element, project_root)
            LangMod-->>Resolver: inferred_path
        end
        
        Resolver-->>Gen: output_path
        
        Note over Gen: テンプレートの選択と適用
        Gen->>LangMod: get_template(element.kind)
        LangMod->>Config: get_custom_template_dir(lang)
        
        alt カスタムテンプレートあり
            Config-->>LangMod: custom_template_path
            LangMod->>FS: read_template(custom_path)
        else デフォルトテンプレート
            LangMod->>LangMod: load_builtin_template()
        end
        
        LangMod-->>Gen: Template
        
        Note over Gen: コンテキスト構築
        Gen->>Gen: build_context(element)
        Gen->>LangMod: enrich_context(context)
        LangMod-->>Gen: enriched_context
        
        Note over Gen: コード生成
        Gen->>Template: render(template, context)
        Template->>Template: replace_placeholders()
        Template->>Template: apply_transforms()
        Template-->>Gen: rendered_code
        
        Gen->>Gen: format_code(rendered_code)
        Gen->>Gen: add_to_generated_files(output_path, code)
    end
    
    Note over Gen: 重複ファイルのマージ処理
    Gen->>Gen: merge_same_file_outputs()
    
    Gen-->>Cmd: GeneratedFile[]
