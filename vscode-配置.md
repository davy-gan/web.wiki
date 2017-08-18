// 将设置放入此文件中以覆盖默认设置
{
    "workbench.iconTheme": "vscode-icons",
    "workbench.colorTheme": "One Dark Pro",
    "editor.fontSize": 14,
    "editor.lineHeight": 24,
    "beautify.language": {
        "js": {
            "type": ["javascript", "json"],
            "filename": [".jshintrc", ".jsbeautifyrc"]
            // "ext": ["js", "json"]
            // ^^ to set extensions to be beautified using the javascript beautifier
        },
        "css": ["css", "scss"],
        "html": ["htm", "html", "twig"]
        // ^^ providing just an array sets the VS Code file type
    },
    "terminal.integrated.fontSize": 14,
    "terminal.integrated.lineHeight": 1.4,
    "vetur.format.html.wrap_attributes": "force",
    "emmet.syntaxProfiles": {
        "vue-html": "html",
        "vue": "html"
    },
    "workbench.statusBar.visible": true,
    "workbench.activityBar.visible": true,
    "html.format.wrapAttributes": "force",
    "html.format.contentUnformatted": null,
    "typescript.format.insertSpaceAfterCommaDelimiter": false,
    "javascript.format.insertSpaceAfterCommaDelimiter": false,
    "editor.tabSize": 2,
    "files.trimTrailingWhitespace": true,
    "window.zoomLevel": 0
}

//.jsbeautifyrc 文件
{
    "brace_style": "collapse,preserve-inline",
    "indent_size": "2",
    "indent_char": " "
}