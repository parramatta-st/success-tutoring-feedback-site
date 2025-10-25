
# Lesson Feedback – v15 (final)

- True black/grey/white dark mode with orange accent.
- All text elements use theme tokens — **no hard-coded colors**.
- Hero/slogans removed; clean header.
- Auto-select single campus; no "Loading…" hang.
- Contacts search + admin; CSV merge/replace.
- Feedback flow with pronoun tokens and undo send.
- Campus-specific email sending via `CAMPUS_MAIL_JSON`.
- Central sent-log webhook and duplicate guard.

## Tokens
`{name} {topic} {they} {them} {their} {theirs} {themself} {is_are} {has_have} {does_do}` (capitalized forms supported).

## Run
```bash
npm install
npm run dev
```

## Deploy
Set env vars (see `.env.example`), push to GitHub or upload ZIP to Vercel.
