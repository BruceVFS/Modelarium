cd D:\Development\Modelarium-Public

$link = (Get-Clipboard -Raw).Trim()

if ($link -notmatch '^https://www\.printables\.com/app/[A-Za-z0-9]+$') {
    throw 'Invalid Printables verification link'
}

Set-Content -Path .\PRINTABLES.md -Value $link -Encoding ASCII

Get-Content .\PRINTABLES.md

git add -- PRINTABLES.md

git diff --cached --check

git commit -m "Add Printables app ownership verification"

git push origin main

git status
