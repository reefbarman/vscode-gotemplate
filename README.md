# Go Template Syntax Highlighting

VS Code extension providing syntax highlighting for Go `text/template` and `html/template` files, with embedded language support for 19 languages.

## Supported Languages

| Language        | File Extensions                                                                                                |
| --------------- | -------------------------------------------------------------------------------------------------------------- |
| HTML            | `.gohtml`, `.html.tmpl`, `.html.tpl`, `.html.gotmpl`, `.html.stmpl`                                            |
| YAML            | `.yml.tpl`, `.yaml.tpl`, `.yml.tmpl`, `.yaml.tmpl`, `.yaml.gotmpl`, `.yml.gotmpl`, `.yml.stmpl`, `.yaml.stmpl` |
| JSON            | `.json.tpl`, `.json.tmpl`, `.json.gotmpl`, `.json.stmpl`                                                       |
| CSS             | `.gocss`, `.css.tmpl`, `.css.tpl`, `.css.gotmpl`, `.css.stmpl`                                                 |
| JavaScript      | `.gojs`, `.js.tmpl`, `.js.tpl`, `.js.gotmpl`, `.js.stmpl`                                                      |
| TypeScript      | `.gots`, `.ts.tmpl`, `.ts.tpl`, `.ts.gotmpl`, `.ts.stmpl`                                                      |
| Go              | `.gogo`, `.go.tmpl`, `.go.tpl`, `.go.gotmpl`, `.go.stmpl`                                                      |
| Shell           | `.gosh`, `.sh.tmpl`, `.sh.tpl`, `.sh.gotmpl`, `.sh.stmpl`                                                      |
| Dockerfile      | `.godockerfile`, `.Dockerfile.tmpl`, `.Dockerfile.tpl`, `.Dockerfile.gotmpl`, `.Dockerfile.stmpl`              |
| PHP             | `.gophp`, `.php.tmpl`, `.php.tpl`, `.php.gotmpl`, `.php.stmpl`                                                 |
| Java            | `.gojava`, `.java.tmpl`, `.java.tpl`, `.java.gotmpl`, `.java.stmpl`                                            |
| R               | `.goR`, `.R.tmpl`, `.R.tpl`, `.R.gotmpl`, `.R.stmpl`                                                           |
| Python          | `.gopython`, `.py.tmpl`, `.py.tpl`, `.py.gotmpl`, `.py.stmpl`                                                  |
| C#              | `.gocsharp`, `.cs.tmpl`, `.cs.tpl`, `.cs.gotmpl`, `.cs.stmpl`                                                  |
| Ruby            | `.goruby`, `.rb.tmpl`, `.rb.tpl`, `.rb.gotmpl`, `.rb.stmpl`                                                    |
| Terraform (HCL) | `.goterraform`, `.tf.tmpl`, `.tf.tpl`, `.tf.gotmpl`, `.tf.stmpl`                                               |
| Markdown        | `.gomarkdown`, `.md.tmpl`, `.md.tpl`, `.md.gotmpl`, `.md.stmpl`                                                |
| XML             | `.goxml`, `.xml.tmpl`, `.xml.tpl`, `.xml.gotmpl`, `.xml.stmpl`                                                 |
| Plain Template  | `.gotmpl`, `.tmpl`, `.tpl`, `.stmpl`                                                                           |

Shell templates also match common dotfile patterns like `.bashrc.tmpl`, `.zshrc.gotmpl`, `config.fish.stmpl`, etc.

## Features

- Full syntax highlighting for Go template directives (`{{ }}`) embedded in any supported host language
- Recognizes `.tmpl`, `.tpl`, `.gotmpl`, and `.stmpl` file extensions across all languages
- Bracket matching and auto-closing for template delimiters
- Support for Speakeasy EasyTemplate SJS (Server-Side JavaScript) blocks

### SJS Template Blocks

This extension supports [Speakeasy EasyTemplate](https://github.com/speakeasy-api/easytemplate) SJS blocks, which allow embedding JavaScript logic directly in templates for code generation. SJS blocks are delimited by `` ```sjs `` and `` sjs``` ``:

```gotmpl
{{ recurse 1 }}
package main

```sjs
var operations = context.Local.Operations || [];
_.each(operations, function(op) {
    render("func " + op.Name + "() error {");
    render("\treturn nil");
    render("}");
});
sjs```

func main() {
    fmt.Println("Hello")
}
```

Inside SJS blocks, you get full JavaScript syntax highlighting. SJS blocks are supported across all embedded language grammars.

## Installation

### From VSIX

Clone the repo and install the bundled `.vsix` from the repository root:

```sh
code --install-extension gotemplate-0.7.0.vsix
```

Or in VS Code: open the Command Palette (`Ctrl+Shift+P`), run **Extensions: Install from VSIX...**, and select the `.vsix` file.
