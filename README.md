# template-case-file-patterns

Template case for selective rendering.

## Covers

- `variables.filePatterns.mode: include`
- Only matching files are rendered
- Non-matching text files preserve EJS markers literally
- Binary-looking files are copied without rendering

## Suggested test

```powershell
node dist\cli\index.js create --git-url <clone-url> --target D:\tmp\template-case-file-patterns --var projectName=pattern-demo --json
```

Expected:

- `rendered/message.txt` contains `pattern-demo`
- `raw/not-rendered.txt` still contains `<%= projectName %>`
- `assets/blob.bin` exists
