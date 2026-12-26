# Companies House data in Clay, with the CompanyStack API

Ready-to-use HTTP API settings for adding UK company data to a Clay table from the [CompanyStack API](https://companystack.co.uk/docs) (CoIntel™ by CompanyStack): find a UK company by name, then enrich it by company number with status, incorporation date, SIC codes, registered office, officer count, latest filed accounts figures and the CompanyStack Health Score.

**Who uses it.** Sales and revenue teams with UK accounts or leads in a Clay table who want the company behind each row: its company number, status, industry code, registered office, the size shown in its filed accounts and a health score, for scoring, routing and writing to a CRM.

CompanyStack is not a native Clay integration. You use Clay's **HTTP API** enrichment with your own CompanyStack API key, so Clay charges its usual actions and no Clay data credits for these calls. Clay lists the HTTP API column on its Growth plan and above (see [clay.com/pricing](https://www.clay.com/pricing)).

## Before you start

1. Create a free CompanyStack API key at <https://companystack.co.uk/signup?product=api>, then copy it from **Dashboard > API keys**. Keys start with `cs_`.
2. In Clay, store the key once as a header account: in an HTTP API column, open the auth settings, choose **HTTP API (Headers) account** and add the header `X-Api-Key` with your key as the value. Clay stores it encrypted at workspace level. A key typed straight into the column's Headers field can be seen by anyone who can open the table.
3. Set the column's rate limit to suit your CompanyStack plan:

| CompanyStack plan | API limit | Clay rate limit setting |
|---|---|---|
| Free | 30 requests a minute, 1,000 a day | 1 request per 2000 ms |
| Starter | 60 a minute, 10,000 a day | 1 request per 1000 ms |
| Business | 200 a minute, 100,000 a day | 3 requests per 1000 ms |

Every recipe below is a `GET` request with no body. `/Company Number` means "insert the Company Number column" using Clay's `/` column picker.

## Recipe 1: Find a UK company by name (Free plan)

- **Method:** GET
- **URL:** `https://api.companystack.co.uk/company/search`
- **Query parameters:** `q` = `/Company Name`, `status` = `active`, `limit` = `1`
- **Header:** `X-Api-Key` (from your header account)

Fields to return (the best match is the first item in `results`):

| Clay column | JSON path |
|---|---|
| Company Number | `results[0].company_number` |
| Registered Name | `results[0].company_name` |
| Status | `results[0].company_status` |
| Incorporated | `results[0].date_of_creation` |
| Registered Office | `results[0].registered_office_address` |
| Matches found | `total` |

Search ranks by the words in the name, so check the match before you rely on it, especially for short or common names. Leave `status` out to include dissolved companies.

## Recipe 2: Enrich by company number (Free plan)

- **URL:** `https://api.companystack.co.uk/company//Company Number` (the company number goes at the end of the path)

| Clay column | JSON path |
|---|---|
| Registered Name | `company_name` |
| Status | `company_status` |
| Company Type | `company_type` |
| Incorporated | `date_of_creation` |
| Registered Office | `registered_office_address` |
| SIC Code | `sic_codes[0].code` |
| SIC Description | `sic_codes[0].description` |
| Accounts Next Due | `accounts.next_due` |
| Accounts Overdue | `accounts.overdue` |
| Last Accounts Made Up To | `accounts.last_made_up_to` |
| Confirmation Statement Overdue | `confirmation_statement.overdue` |
| Outstanding Charges | `mortgages.outstanding_count` |
| Website | `website.url` (empty when no website has been matched to the company) |
| Website Domain | `website.domain` |
| Data As At | `data_freshness.as_at` |

A company can have up to four SIC codes; `sic_codes` is the full list. Numbers made only of digits work with or without leading zeros (`445790` and `00445790` both work), which helps when a spreadsheet has dropped them. Prefixed numbers such as `SC123456` must be entered in full.

## Recipe 3: Officer count (Starter plan and above)

- **URL:** `https://api.companystack.co.uk/officers/company//Company Number`

| Clay column | JSON path |
|---|---|
| Active Officers | `active_count` |
| Resigned Officers | `resigned_count` |
| First Officer Name | `items[0].name` |
| First Officer Role | `items[0].officer_role` |

`active_count` counts current appointments (directors, secretaries and LLP members), not distinct people.

## Recipe 4: Latest filed accounts figures (Starter plan and above; 100 a day on Free)

- **URL:** `https://api.companystack.co.uk/accounts//Company Number`
- **Query parameters:** `limit` = `1`

| Clay column | JSON path |
|---|---|
| Accounts Period End | `latest.period_end` (a date-time, for example 2025-12-27T00:00:00.000Z) |
| Accounts Basis | `latest.basis` (group or company) |
| Turnover | `latest.profit_and_loss.turnover` |
| Profit Before Tax | `latest.profit_and_loss.profit_before_tax` |
| Total Assets | `latest.balance_sheet.assets.total_assets` |
| Cash at Bank | `latest.balance_sheet.assets.cash_at_bank` |
| Net Assets | `latest.balance_sheet.net_position.net_assets` |
| Employees | `latest.employees` |
| Currency | `latest.currency` |

Most small UK companies file without a profit and loss account, so turnover and profit are often empty. The figures are read by software from the accounts each company filed and are shown as filed; CompanyStack does not audit or check them.

## Recipe 5: Health Score (Starter plan and above; shares the 100 a day on Free)

- **URL:** `https://api.companystack.co.uk/intelligence/health//Company Number`

| Clay column | JSON path |
|---|---|
| Health Score | `overall_score` (0 to 100) |
| Health Grade | `grade` |
| Risk Level | `risk_level` |
| Red Flags | `red_flags` (a list of sentences) |
| Positive Signals | `positive_signals` |

The Health Score is a rules-based indicator built from public records. It is not a credit rating or financial advice.

## Pay as you go

If your plan does not include an endpoint, prepaid CompanyStack credits can pay for the call instead: 1 credit for a standard lookup and 3 for filed accounts and financial figures. Credits start at £10 for 1,000. Details: <https://companystack.co.uk/pricing> and <https://companystack.co.uk/llms.txt>.

## Errors

| Status | Meaning |
|---|---|
| 401 | The key is wrong or revoked. Copy the whole key again. |
| 403 | Your plan does not include this endpoint and you have no credits. The response includes a link to the plans. |
| 404 | No company with that number. |
| 429 | Rate limit reached. Lower the Clay rate limit setting. |

## Machine-readable settings

The [`configs/`](configs) folder holds each recipe as JSON (method, URL, query, header and field paths), for anyone setting Clay up from a script or keeping settings in version control.

## Other ways to use the same data

- In code: the [Python client](https://github.com/CompanyStackLtd/companystack-python) and the [JavaScript and TypeScript client](https://github.com/CompanyStackLtd/companystack-js) cover the whole API, including figures from filed accounts, health scores, KYB checks and the register change feed.
- In an assistant: the [MCP server](https://github.com/CompanyStackLtd/companystack-mcp) for Claude, Cursor and other MCP clients.
- In an agent framework: [LangChain tools](https://github.com/CompanyStackLtd/langchain-companystack), [CrewAI tools](https://github.com/CompanyStackLtd/crewai-companystack) and a [Composio toolkit](https://github.com/CompanyStackLtd/composio-companystack).
- Without code: [n8n nodes](https://github.com/CompanyStackLtd/n8n-nodes-companystack) and Clay recipes (this repository).
- How this differs from the Companies House API: [the comparison](https://companystack.co.uk/compare/companies-house).

## About the data

The data is a copy of public registers, mainly the Companies House register, and can be incomplete or out of date. Check the Companies House record before you rely on it for a legal or credit decision. CompanyStack is not affiliated with or endorsed by Companies House or Clay. Contains public sector information licensed under the Open Government Licence v3.0. Use of the API is under [CompanyStack's terms](https://companystack.co.uk/terms).

Questions: support@companystack.co.uk
