sequenceDiagram
    autonumber
    participant ExtPlugin as 外部プラグイン
    participant TddAPI as tdd-skeleton API
    participant LangReg as Language Registry
    participant Validator as Module Validator
    participant TemplateReg as Template Registry
    participant Config as Config Manager

    Note over ExtPlugin: 新言語モジュールの登録
    ExtPlugin->>TddAPI: register_language(module_definition)
    
    TddAPI->>Validator: validate_module(module_definition)
    
    Note over Validator: 必須フィールドの検証
    Validator->>Validator: check_required_fields()
    Validator->>Validator: check_interface_compliance()
    
    alt 検証成功
        Validator-->>TddAPI: valid
        
        TddAPI->>LangReg: register(name, module)
        LangReg->>LangReg: modules[name] = module
        LangReg->>LangReg: update_extension_map(module.file_extensions)
        LangReg-->>TddAPI: ok
        
        TddAPI-->>ExtPlugin: success
    else 検証失敗
        Validator-->>TddAPI: invalid(errors)
        TddAPI-->>ExtPlugin: error(errors)
    end

    Note over ExtPlugin: カスタムテンプレートの登録
    ExtPlugin->>TddAPI: register_template(lang, name, template)
    
    TddAPI->>TemplateReg: register(lang, name, template)
    TemplateReg->>TemplateReg: validate_template(template)
    
    alt テンプレート有効
        TemplateReg->>TemplateReg: templates[lang][name] = template
        TemplateReg-->>TddAPI: ok
        TddAPI-->>ExtPlugin: success
    else テンプレート無効
        TemplateReg-->>TddAPI: error
        TddAPI-->>ExtPlugin: error
    end

    Note over ExtPlugin: カスタムリゾルバの登録
    ExtPlugin->>TddAPI: register_resolver(lang, resolver_fn)
    
    TddAPI->>Config: set_custom_resolver(lang, resolver_fn)
    Config-->>TddAPI: ok
    TddAPI-->>ExtPlugin: success

    Note over ExtPlugin: 登録済みモジュールの拡張
    ExtPlugin->>TddAPI: extend_language(lang, extensions)
    
    TddAPI->>LangReg: get_module(lang)
    LangReg-->>TddAPI: existing_module
    
    TddAPI->>TddAPI: merge_extensions(existing_module, extensions)
    TddAPI->>LangReg: update_module(lang, merged_module)
    LangReg-->>TddAPI: ok
    
    TddAPI-->>ExtPlugin: success
