```javascript
{
  "emmet.syntaxProfiles": {
    "vue-html": "html",
    "vue": "html"
  },
  "files.associations": {
    "*.ejs": "html",
    "*.twig": "html",
    "*.cjson": "jsonc",
    "*.wxss": "css",
    "*.wxs": "javascript",
    "*.json": "javascript"
  },
  "beautify.language": {
    "js": {
      "type": ["json"],
      "filename": [".jshintrc", ".jsbeautify"]
    },
    "css": ["css", "scss"],
    "html": ["htm", "html", "twig", "ejs"]
  },
  "javascript.validate.enable": false,
  "css.validate": false,
  "editor.fontSize": 14,
  "editor.lineHeight": 24,
  "terminal.integrated.fontSize": 14,
  "terminal.integrated.lineHeight": 1.4,
  "git.confirmSync": false,
  "workbench.statusBar.visible": true,
  "workbench.activityBar.visible": true,
  "workbench.colorTheme": "One Dark Pro",
  "extensions.autoUpdate": false,
  "window.zoomLevel": 0,
  "git.enableSmartCommit": true,
  "editor.wordWrap": "on",
  "prettier.singleQuote": true,
  "prettier.semi": false,
  // "html.format.wrapAttributes": "force-expand-multiline",
  "vetur.format.defaultFormatter.html": "js-beautify-html",
  "vetur.format.defaultFormatter.js": "vscode-typescript",
  "javascript.format.insertSpaceBeforeFunctionParenthesis": true,
  "vetur.format.defaultFormatterOptions": {
    "js-beautify-html": {
      "wrap_attributes": "aligned-multiple",
      "singleQuote": false
    },
    "prettyhtml": {
      "printWidth": 100,
      "singleQuote": false,
      "wrapAttributes": false,
      "sortAttributes": true
    },
    "prettier": {
      "semi": false,
      "singleQuote": true
    }
  },
  "terminal.integrated.shell.linux": "/bin/bash",
  "terminal.integrated.shell.osx": "/bin/zsh",
  "terminal.integrated.fontFamily": "Hack Nerd Font",
  "emmet.includeLanguages": {
    "javascript": "javascriptreact",
    "wxml": "html"
  },
  "sublimeTextKeymap.promptV3Features": true,
  "editor.multiCursorModifier": "ctrlCmd",
  "editor.snippetSuggestions": "top",
  // "editor.fontFamily": "Ayuthaya, Menlo, Monaco, 'Courier New', monospace",
  "typescript.validate.enable": true,
  // "eslint.autoFixOnSave": true,
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "html"
    // "vue"
    // {
    // "language": "vue"
    // "autoFix": true
    // }
  ],
  "[javascript]": {
    "editor.defaultFormatter": "vscode.typescript-language-features"
  },
  // "editor.formatOnSave": true,
  "editor.tabSize": 2,
  "workbench.iconTheme": "vscode-icons",
  // "editor.parameterHints": true,
  "editor.quickSuggestions": {
    "other": true,
    "comments": true,
    "strings": true
  },
  "vsicons.dontShowNewVersionMessage": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "search.followSymlinks": false,
  // "files.exclude": {
  //   "**/.git": true,
  //   "**/.svn": true,
  //   "**/.hg": true,
  //   "**/CVS": true,
  //   "**/.DS_Store": true,
  //   "**/tmp": true,
  //   "**/node_modules": true,
  //   "**/bower_components": true,
  //   "**/dist": true
  // },
  "files.watcherExclude": {
    "**/.git/objects/**": true,
    "**/.git/subtree-cache/**": true,
    "**/node_modules/**": true,
    "**/tmp/**": true,
    "**/bower_components/**": true,
    "**/dist/**": true
  },
  "[vue]": {
    "editor.defaultFormatter": "octref.vetur"
  },
  "diffEditor.ignoreTrimWhitespace": false,
  "minapp-vscode.disableAutoConfig": true,
  "git.autofetch": true,
  "[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[less]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[jsonc]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[scss]": {
    "editor.defaultFormatter": "michelemelluso.code-beautifier"
  },
  "path-intellisense.mappings": {
    "@": "${workspaceRoot}/src"
  },
  "gitlens.advanced.messages": {
    "suppressCommitHasNoPreviousCommitWarning": true
  },
  // 控制选取范围是否有圆角
  "editor.roundedSelection": false,
  "http.proxyAuthorization": "false",
  // 是否已启用自动刷新
  "git.autorefresh": true,
  // 控制终端游标是否闪烁。
  "terminal.integrated.cursorBlinking": true,
  // 一个制表符等于的空格数。该设置在 `editor.detectIndentation` 启用时根据文件内容进行重写。
  "editor.tabSize": 2,
  // By default, common template. Do not modify it!!!!!
  "editor.formatOnType": true,
  "editor.detectIndentation": false,
  "search.exclude": {
    "**/node_modules": true,
    "**/bower_components": true
  },
  //保存时eslint自动修复错误
  "editor.formatOnSave": true,
  // Enable per-language
  //配置 ESLint 检查的文件类型
  "editor.quickSuggestions": {
    "strings": true
  },
  // 开启eslint自动修复js/ts功能
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "editor.maxTokenizationLineLength": 200000,
  // Enable per-language
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "javascript.format.insertSpaceAfterFunctionKeywordForAnonymousFunctions": false,
  "[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[jsonc]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[vue]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[typescriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "prettier.printWidth": 300, // 每行最大宽度
  "prettier.tabWidth": 2, // 制表符宽度
  "prettier.useTabs": false, // 是否使用 tab 代替 space(空格)
  "prettier.semi": false, // 句尾是否自动补全“分号”
  "prettier.singleQuote": true, // 启用单引号
  "prettier.quoteProps": "consistent", // 对象引号 as-needed|consistent|preserve 按需|保持一致|遵循原格式
  "prettier.jsxSingleQuote": false, // JSX 文件中使用单引号代替双引号
  "prettier.trailingComma": "none", // 尾随逗号
  "prettier.bracketSpacing": true, // 括号空格
  "prettier.jsxBracketSameLine": true, // 将多行 JSX 元素的 > 放置于最后一行的末尾
  "prettier.arrowParens": "avoid", // 箭头函数圆括号
  "prettier.htmlWhitespaceSensitivity": "css", // 空格敏感度 css|strict|ignore
  "prettier.vueIndentScriptAndStyle": false,
  "prettier.endOfLine": "lf", // 收尾 auto|lf|crlf|cr
  "prettier.proseWrap": "never" // MakeDown超长折行 always|never|preserve 总是|从不|遵循原格式
}

```