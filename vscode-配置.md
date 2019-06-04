```javascript
{
 // 强制单引号
 "prettier.singleQuote": true,
 // 尽可能控制尾随逗号的打印
 "prettier.trailingComma": "all",
 // 开启 eslint 支持
 "prettier.eslintIntegration": true,
 // 保存时自动fix
 "eslint.autoFixOnSave": true,
 // 添加 vue 支持
 "eslint.validate": [
  "javascript",
  "javascriptreact",
  {
   "language": "vue",
   "autoFix": true
  }
 ],
 // 使用插件格式化 html
 "vetur.format.defaultFormatter.html": "js-beautify-html",
 // 格式化插件的配置
 "vetur.format.defaultFormatterOptions": {
  "js-beautify-html": {
   // 属性强制折行对齐
   "wrap_attributes": "force-aligned",
  }
 }
}
// 对属性进行换行。
// - auto: 仅在超出行长度时才对属性进行换行。
// - force: 对除第一个属性外的其他每个属性进行换行。
// - force-aligned: 对除第一个属性外的其他每个属性进行换行，并保持对齐。
// - force-expand-multiline: 对每个属性进行换行。
// - aligned-multiple: 当超出折行长度时，将属性进行垂直对齐。

"vetur.format.defaultFormatterOptions": {
    "js-beautify-html": {
       "wrap_attributes": "auto",
    }
},
{
  "emmet.syntaxProfiles": {
    "vue-html": "html",
    "vue": "html"
  },
  "files.associations": {
    "*.ejs": "html",
    "*.twig": "html"
  },
  "beautify.language": {
    "js": {
      "type": ["json"],
      "filename": [".jshintrc", ".jsbeautifyrc"]
    },
    "css": ["css", "scss", "less"],
    "html": ["htm", "html", "twig", "ejs", "velocity"]
  },
  "html.format.wrapAttributes": "force-expand-multiline",
  "gitlens.advanced.messages": {
    "suppressCommitHasNoPreviousCommitWarning": false,
    "suppressCommitNotFoundWarning": false,
    "suppressFileNotUnderSourceControlWarning": false,
    "suppressGitVersionWarning": false,
    "suppressLineUncommittedWarning": false,
    "suppressNoRepositoryWarning": false,
    "suppressResultsExplorerNotice": false,
    "suppressShowKeyBindingsNotice": true,
    "suppressUpdateNotice": false,
    "suppressWelcomeNotice": true
  },
  "editor.fontSize": 16,
  "editor.tabSize": 2,
  "terminal.integrated.fontSize": 15,
  "editor.lineHeight": 24,
  "editor.fontFamily": "Ayuthaya, Menlo, Monaco, 'Courier New', monospace",
  "editor.wordWrap": "on",
  "workbench.colorTheme": "One Dark Pro",
  "sublimeTextKeymap.promptV3Features": true,
  "editor.formatOnSave": false,
  "editor.multiCursorModifier": "ctrlCmd",
  "editor.snippetSuggestions": "top",
  "editor.formatOnPaste": false,
  "eslint.autoFixOnSave": true,
  "emmet.includeLanguages": {
    "javascript": "javascriptreact",
    "velocity": "html"
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    // "html",
    {
      "language": "vue",
      "autoFix": true
    }
  ],
  "javascript.validate.enable": false,
  "prettier.singleQuote": true,
  "prettier.eslintIntegration": true,
  "css.validate": false,
  "scss.validate": false,
  "window.zoomLevel": 0,
  "gitlens.historyExplorer.enabled": true,
  "git.confirmSync": false,
  "javascript.updateImportsOnFileMove.enabled": "never",
  "git.ignoreMissingGitWarning": true,
  "gitlens.views.fileHistory.enabled": true,
  "gitlens.views.lineHistory.enabled": true,
  "terminal.integrated.rendererType": "dom",
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "workbench.iconTheme": "vscode-icons"
}

```