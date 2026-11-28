# Deploy with a permanent database (Supabase + Streamlit Cloud)

The app picks its database from ONE setting:
* `DATABASE_URL` empty  -> local SQLite file `parentcare.db` (demo / tests; wiped on free cloud hosting)
* `DATABASE_URL` set    -> hosted PostgreSQL (data is permanent, shared by every device)

## Steps
1. supabase.com -> New project (region close to you) -> save the database password.
2. Project -> **Connect** -> copy the **Session pooler** string (not "Direct connection").
3. Replace `[YOUR-PASSWORD]` with your password. If it contains symbols like `@ # / : ?`, URL-encode them
   (`@` -> `%40`, `#` -> `%23`, `/` -> `%2F`, `:` -> `%3A`, `?` -> `%3F`) or choose a simple password.
4. Streamlit Cloud -> your app -> Settings -> Secrets:
   ```toml
   DATABASE_URL = "postgresql://postgres.xxxx:PASSWORD@aws-0-xx.pooler.supabase.com:5432/postgres"
   GROQ_API_KEY = "..."
   ```
5. Reboot the app. Tables are created automatically on first start. The demo family is added if the database is empty.

Never commit the DATABASE_URL to GitHub.
