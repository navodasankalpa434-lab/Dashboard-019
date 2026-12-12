ShadowXcheatZz Dashboard – FFGlory-ready Flask package

FILES (all four files are required)
- app.py: Flask application, existing dashboard, and server-side FFGlory integration
- requirements.txt: Flask and Gunicorn dependencies only
- Procfile: production Gunicorn start command
- README_DEPLOY.txt: deployment and FFGlory API-key setup instructions

DEPLOY
1. Back up your current project files and database before replacing anything.
2. Upload/extract all four files into the project root (the same folder as app.py).
3. Install dependencies with: pip install -r requirements.txt
4. Start locally with: python app.py
5. On a Procfile-compatible host, the Procfile starts Gunicorn automatically.

FFGLORY API KEY SETUP (do this after deploying)
1. Sign in to your FFGlory account and open https://ffglory.pro/api-docs.
2. Copy your account API key. Do not send it in chat or put it in app.py, HTML, JavaScript, or a public repository.
3. Open your hosting provider's service/project settings and find Environment Variables (sometimes called Config Vars or Secrets).
4. Add a variable with this exact name: FFGLORY_API_KEY
5. Set its value to your private FFGlory account API key (the value beginning with ak_).
6. Save the setting and restart/redeploy the web service.
7. Sign in to ShadowXcheatZz as the main admin, open Settings, then FFGlory Panel. The page checks the connection when opened.

The API key is read on the server from the environment. It is not included in the browser page or sent to resellers. FFGlory actions are main-admin-only because they use the configured FFGlory account and its credits. The API integration uses Python's built-in urllib; no extra package is needed.

FFGLORY PANEL FEATURES
- Account name, basic credits, premium credits and maximum groups
- Available region list and credit pricing
- Launch a glory group for a selected region and clan ID
- View groups and request glory/clan information
- Restart, stop or permanently delete a group
- Create coupons and cancel active coupons

HOSTING / STABILITY NOTES
- Procfile uses one Gunicorn worker because this dashboard tracks online presence in process memory. Do not increase the worker count unless online-presence tracking is moved to shared storage.
- FFGlory calls have a short network timeout. The overview reads account, pricing, groups and coupons concurrently so a slow upstream request does not cause four serial waits. A temporary FFGlory outage shows an error in the FFGlory page; it should not stop the rest of the dashboard.
- No package can guarantee that an external hosting provider will never restart or crash. Host limits, network outages and platform changes remain outside this app's control.
- The app uses SQLite at DB_PATH (defaults to dashboard.db). Use a persistent disk or a managed database for production. Some hosts, including Heroku dynos, have ephemeral local filesystems; their local SQLite database can be lost on restart/replacement. Keep regular backups. This package has not been migrated to PostgreSQL.

FIRST ADMIN
For a brand-new database, set ADMIN_USER and ADMIN_PASS as environment variables before the first start. ADMIN_PASS should be at least 6 characters. Existing admin accounts are not overwritten by these variables.

CHECKS
- Python syntax: python -m py_compile app.py
- Local run: python app.py
- Dashboard: sign in as the main admin, then open Settings > FFGlory Panel.
- If the page reports that the key is missing, re-check the exact environment variable name and restart the service.
- If it reports an authentication error, confirm that the copied FFGlory API key is active and belongs to the intended account.
