- [Home](Home)
- Project setup
  - [The config.json file][config]
  - [Authentication params][auth_params]
  - [Code highlights][code_highlights]
  - [Gemini fine-tuning (advanced)][ft]
  - [Installation / Deployment][deployment]
  - [Create a recurring job with Cloud Scheduler][scheduler]
- API Reference
  - [Content endpoint][content]
    - [Query params][query_params]
    - [Body params][body_params]
      - First term source config
        - [From Google Sheets][gs]
        - [From BigQuery][bq]
        - [From List of Terms][lt]
      - Second term source config
        - [From Google Sheets][s_gs]
        - [From Google Trends][s_gt]
        - [From Google Trends][s_gt]
        - [From BigQuery][s_bq]
      - Output config
        - [To SA360 or DV360][sa_dv]
        - [To ACS (DEPRECATED)][acs]
    - [Request examples][examples]
    - [Response examples][r_examples]
  - [Tasks endpoint][tasks]

[config]: https://github.com/google-marketing-solutions/topic-mine/wiki/The-config.json-file
[auth_params]: https://github.com/google-marketing-solutions/topic-mine/wiki/Authentication-params
[code_highlights]: https://github.com/google-marketing-solutions/topic-mine/wiki/Code-highlights
[ft]: https://github.com/google-marketing-solutions/topic-mine/wiki/Gemini-fine%E2%80%90tuning-(advanced)
[deployment]: https://github.com/google-marketing-solutions/topic-mine/wiki/Installation--%E2%80%90-Deployment
[scheduler]: https://github.com/google-marketing-solutions/topic-mine/wiki/Create-a-recurring-job-with-Cloud-Scheduler
[content]: https://github.com/google-marketing-solutions/topic-mine/wiki/Content-endpoint
[query_params]: https://github.com/google-marketing-solutions/topic-mine/wiki/Query-params
[body_params]: https://github.com/google-marketing-solutions/topic-mine/wiki/Body-params
[gs]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BGoogle-Sheets%5D-Body-params-for-first-term-config
[bq]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BBigQuery%5D-Body-params-for-first-term-config
[lt]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BList-of-terms%5D-Body-params-for-first-term-config
[s_gs]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BGoogle-Sheets%5D-Body-params-for-second-term-config
[s_gt]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BGoogle-Trends%5D-Body-params-for-second-term-config
[s_bq]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BBigQuery%5D-Body-params-for-second-term-config
[s_ss]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BSearch-Scout%5D-Body-params-for-second-term-config
[sa_dv]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BSA360-or-DV360%5D-body-params-for-output-configuration
[acs]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BACS-(DEPRECATED)%5D-Body-params-for-output-config
[examples]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BContent%5D-Request-examples
[r_examples]: https://github.com/google-marketing-solutions/topic-mine/wiki/%5BContent%5D-Response-examples
[tasks]: https://github.com/google-marketing-solutions/topic-mine/wiki/Tasks-endpoint