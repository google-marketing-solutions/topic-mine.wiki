| Parameter              | Required                    | Description                                | Allowed Values                       |
|------------------------|-----------------------------|--------------------------------------------|--------------------------------------|
| `destination`          | Yes                         | Output format                              | `dv360feed`, `sa360feed`, `acsfeed`  |
| `first-term`           | Yes                         | First term (product/brand/services) source | `spreadsheet`, `big_query`           |
| `second-term`          | No                          | Second term (trends) source | `spreadsheet`,`google_trends`, `search_scout`, None |
|`must-find-relationship`| If `second-term` is present | Required if `second-term` is present       | `true`, `false`                      |
