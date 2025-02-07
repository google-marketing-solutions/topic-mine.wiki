| Parameter              | Required                    | Description                                | Allowed Values                       |
|------------------------|-----------------------------|--------------------------------------------|--------------------------------------|
| `destination`          | Yes                         | Output format. The output of Topic Mine will have the format compatible with the specified platform. | `dv360feed`, `sa360feed`, `acsfeed`  |
| `first-term`           | Yes                         | First term (product/brand/services) source | `spreadsheet`, `big_query`, `list_of_terms` |
| `second-term`          | No                          | Second term (trends) source | `spreadsheet`,`google_trends`, `big_query`, `search_scout`, None |
|`must-find-relationship`| If `second-term` is present | Required if `second-term` is present. If `true`, it will generate content for each product-trend pair that are related to each other. If `false`, it will generate content even for product-trend pairs that are not related to each other. | `true`, `false`                      |
