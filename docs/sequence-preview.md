sequenceDiagram
    autonumber
    participant Cmd as Commands
    participant Preview as Preview Window
    participant User as ユーザー
    participant Config as Config Manager
    participant FS as File System
    participant Buffer as Buffer Manager
    participant Notify as Notification

    Cmd->>Config: get_ui_settings()
    Config-->>Cmd: ui_config

    Note over Cmd: プレビュー表示
    Cmd->>Preview: show(generated_files[], ui_config)
    
    alt preview_split == "float"
        Preview->>Buffer: create_floating_window()
    else preview_split == "vertical"
        Preview->>Buffer: vsplit()
    else preview_split == "horizontal"
        Preview->>Buffer: split()
    end
    
    Buffer-->>Preview: preview_bufnr
    
    loop 各 GeneratedFile
        Preview->>Preview: format_for_display(file)
        Preview->>Buffer: append_lines(preview_bufnr, content)
    end
    
    Preview->>Buffer: set_filetype(preview_bufnr, "diff")
    Preview->>Buffer: set_readonly(preview_bufnr, true)
    Preview-->>User: プレビュー表示完了

    Note over User: ユーザーの判断
    alt 承認 (確認キー押下)
        User->>Cmd: confirm()
        
        Cmd->>Config: get_confirm_before_write()
        Config-->>Cmd: confirm_setting
        
        opt confirm_before_write == true
            Cmd->>Notify: prompt("生成しますか? [y/N]")
            Notify-->>User: 確認ダイアログ
            User->>Notify: "y"
            Notify-->>Cmd: confirmed
        end
        
        Note over Cmd: ファイル書き込み処理
        loop 各 GeneratedFile
            Cmd->>FS: file_exists(output_path)
            FS-->>Cmd: exists?
            
            alt ファイルが存在しない
                Cmd->>FS: ensure_directory(parent_dir)
                FS-->>Cmd: ok
                Cmd->>FS: write_file(output_path, content)
                FS-->>Cmd: success
            else ファイルが既に存在
                Cmd->>Notify: prompt("上書きしますか?")
                Notify-->>User: 確認
                User->>Notify: response
                
                alt 上書き許可
                    Cmd->>FS: write_file(output_path, content)
                else マージ選択
                    Cmd->>FS: read_file(output_path)
                    FS-->>Cmd: existing_content
                    Cmd->>Cmd: merge_content(existing, new)
                    Cmd->>FS: write_file(output_path, merged)
                else キャンセル
                    Cmd->>Cmd: skip_file()
                end
            end
        end
        
        opt auto_save == true
            Cmd->>Buffer: save_current_buffer()
        end
        
        opt open_generated_file == true
            Cmd->>Buffer: edit(first_generated_file.path)
        end
        
        Cmd->>Preview: close()
        Cmd->>Notify: info("N個のファイルを生成しました")
        
    else キャンセル (ESC or q)
        User->>Preview: cancel()
        Preview->>Preview: close()
        Preview-->>Cmd: cancelled
        Cmd->>Notify: info("キャンセルしました")
    end
