client_id and client_secret: Google Cloud console -> APIs & Services -> Credentials -> + Create credentials -> OAuth Client ID -> Desktop app

refresh_token:
1. Download credentials file generated in previous step
2. Rename it `creds.json` and paste inside `refresh_token_generator` folder
3. Run `refresh_token_generator.py`
4. Open url shown in terminal and follow steps
5. Once allowed permission, a site unreachable will appear in the web browser. Do not close it, copy the full url from the browser
6. Paste url in terminal and hit enter
7. Refresh token will be provided

login_customer_id: Usually at the top right of Google Ads console with a format similar to XXX-XXX-XXXX. Copy without dashes or hyphens.

google_ads_developer_token: Follow instructions [here](https://developers.google.com/google-ads/api/docs/get-started/dev-token)

gemini_api_token: Follow instructions [here](https://aistudio.google.com/app/apikey)
