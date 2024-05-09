Before using this program, you will need to configure it with your specific credentials and settings. Here are the initial steps:

1. Clone the repository to your local machine.
2. Set up `config.json` file
3. Run `deploy.sh` script
4. Share the spreadsheet(s) that are going to be used with the newly-created service account with edit permission (more details below)

The `config.json` file contains important settings and credentials required for the program to function. You must duplicate the file `config.json.example`, rename it to `config.json` and then edit this file to include your specific information. Here is an example of the `config.json` file:

```json
{
    "advertiser": "Company or brand name.",
    "project_id": "Google Cloud Platform proyect id to deploy Topic Mine.",
    "project_region": "Google Cloud Platform proyect id to retrieve data from - e.g.: us-central1.",
    "client_id": "Your client id - see Authentication params below.",
    "client_secret": "Your client secret - see Authentication params below.",
    "refresh_token": "Your refresh token - see Authentication params below.",
    "login_customer_id": "Your Google Ads customer id - see Authentication params below.",
    "google_ads_developer_token": "Your Google Ads developer token - see Authentication params below.",
    "gemini_api_token": "Your Gemini API token - see Authentication params below.",
    "cloud_run_service": "Cloud run service name to be created, e.g: topic-mine.",
    "service_account_name": "GCP service account name to be created, e.g: topic-mine-service-account.",
    "language": "Language to generate content. Supported values: ES, EN, PT.",
    "country": "Country for which the ads are for. E.g.: Mexico.",
}
```