### ChatBot Message Rendering Markdown Support

The chatbot message rendering supports the following spec:
- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
  - See cheatsheet & example here: https://sindresorhus.com/github-markdown-css/
- TeX math rendering via KaTeX
  - Usage & Instruction: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions
- [Definition Lists Syntax of php-markdown](https://michelf.ca/projects/php-markdown/extra/#def-list)
- [Auto turn soft line endings into hard breaks](https://github.com/remarkjs/remark-breaks#when-should-i-use-this)
- [Embed local images as data URIs]()
  - e.g. `![A pink square](data:image/png;base64,iVBORw0…)`
- [Extended Table Syntax](https://www.npmjs.com/package/remark-extended-table#user-content-extended-table-syntax)