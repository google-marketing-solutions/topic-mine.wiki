The `config.json` file contains important settings and credentials required for the program to function. You must duplicate the file `config.json.example`, rename it to `config.json` and then edit this file to include your specific information. 

To duplicate the file with the terminal:

1. Open a terminal
2. Navigate using the `cd` command to the root directory of the project
3. Check that you are in the right folder with the command `ls`. It should show a list of files and directories, and among them you should see the `config.json.example` file
4. Run the following command:

```bash
cp config.json.example config.json
```

Here is an example of the `config.json` file with the fields you will have to change:

```json
{
    "advertiser": "Company or brand name.",
    "project_id": "Google Cloud Platform project id to deploy Topic Mine - e.g.: my-project.",
    "project_region": "Optional, recommended to skip - use only if another service deployment region other than us-central1 is preferred.",
    "client_id": "Optional, recommended to skip - use only if project-level authentication is preferred.",
    "client_secret": "Optional, recommended to skip - use only if project-level authentication is preferred.",
    "refresh_token": "Optional, recommended to skip - use only if project-level authentication is preferred.",
    "login_customer_id": "Your Google Ads customer id - see Authentication params below.",
    "google_ads_developer_token": "Your Google Ads developer token - see Authentication params below.",
    "gemini_api_token": "Your Gemini API token - see Authentication params below.",
    "cloud_run_service": "Cloud run service name to be created, e.g: topic-mine.",
    "service_account_name": "GCP service account name to be created, e.g: topic-mine-service-account.",
    "language": "Language to generate content. Supported values: ES, EN, PT.",
    "country": "Country for which the ads are for. E.g.: Mexico.",
}
```