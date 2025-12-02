# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Neovim plugin for TDD (Test-Driven Development) skeleton code generation**. The plugin analyzes test files to detect unresolved/unimplemented classes, methods, and namespaces, then automatically generates skeleton code with proper structure and stubs.

**Current Status:** Planning/Design Phase - The repository contains comprehensive technical specifications in Japanese, but no implementation code yet. The directory structure is prepared but empty.

## Project Architecture

The plugin follows a modular, language-extensible design:

```
lua/tdd-skeleton/
├── init.lua              -- Entry point
├── config.lua            -- Configuration management
├── core/                 -- Core engine modules
│   ├── analyzer.lua      -- Code analysis engine (Tree-sitter based)
│   ├── generator.lua     -- Skeleton generation engine
│   ├── template.lua      -- Template engine
│   └── resolver.lua      -- Output path resolution
├── languages/            -- Language-specific modules
│   ├── init.lua          -- Language module registry
│   ├── csharp/           -- C# support (primary target)
│   │   ├── init.lua
│   │   ├── parser.lua    -- Tree-sitter queries for C#
│   │   ├── generator.lua -- C# code generation logic
│   │   └── templates/    -- C# code templates
│   └── _base.lua         -- Base class for language modules
├── ui/                   -- User interface components
│   ├── commands.lua      -- Vim command definitions
│   ├── picker.lua        -- Telescope integration
│   └── preview.lua       -- Preview window
└── utils/                -- Utility modules
    ├── fs.lua            -- File system operations
    ├── buffer.lua        -- Buffer operations
    └── logger.lua        -- Logging
```

## Core Workflow

1. **Analysis Phase**: Parse test file with Tree-sitter to detect unresolved elements (classes, methods, namespaces)
2. **Selection Phase**: Present detected elements via Telescope picker for user selection
3. **Generation Phase**: Apply language-specific templates to generate skeleton code
4. **Preview Phase**: Show generated code in preview window
5. **Write Phase**: Write files to disk after user confirmation

## Key Design Principles

- **Single Command Execution**: Complete workflow from analysis to generation with one command
- **Context Preservation**: All operations occur without leaving the current file
- **Extensibility First**: Modular design for easy addition of new programming languages
- **User Control**: Full customization of templates and output paths

## Language Module Interface

Each language module must implement:

```lua
---@class LanguageModule
local M = {}

M.name = "language_name"
M.file_extensions = { "ext" }
M.tree_sitter_lang = "tree_sitter_parser_name"

-- Detect unresolved elements in buffer
function M.analyze(bufnr) end

-- Generate skeleton code for element
function M.generate(element, options) end

-- Resolve output path for generated file
function M.resolve_output_path(element, project_root) end

return M
```

## Target Languages

- **C#**: Primary target language (initial support)
- **TypeScript, Go, Rust, Python**: Planned for future versions

## Main Commands (Planned)

- `:TddGenerate [path]` - Detect and generate skeleton code (interactive mode)
- `:TddGenerateAll [path]` - Generate all detected unresolved elements
- `:TddAnalyze` - Detect unresolved elements only (output to QuickFix)
- `:TddPreview` - Preview generated code
- `:TddConfig [key] [value]` - View/edit configuration

## Dependencies

- **Required**: nvim-treesitter
- **Optional**: telescope.nvim (for picker UI), nvim-lspconfig (for enhanced diagnostics)
- **Minimum Neovim Version**: 0.9.0

## Documentation

All design documentation is in `docs/` (written in Japanese):

- `nvim-tdd-skelton-specificatio.md` - Complete technical specification
- `sequence-*.md` - Sequence diagrams for various workflows
  - Main flow, analysis, generation, preview, initialization, extension API

## Development Approach

This plugin is being developed using TDD principles:
- Write tests first
- Maintain loose coupling between modules
- Design for zero changes to existing code when adding new languages

## Template System

Templates are Lua-based with `${placeholder}` syntax. Each template includes:
- Template metadata (name, description)
- Content template with placeholders
- Transform function to map context to placeholders

Example context variables:
- `name`, `namespace`, `access_modifier`, `base_class`
- `parameters`, `return_type`, `is_async`, `is_static`
