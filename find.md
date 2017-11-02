# Find (linux)

```
find . ! -path "*/node_modules/*" ! -path "*/dist/*" ! -path "*/test/*" -path "*-worker/src/*" -type f ! -name *.d.ts -name *.ts -exec grep " getBy" '{}' \; -print
```