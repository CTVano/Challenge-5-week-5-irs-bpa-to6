# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

`get_score` sends one return as a JSON body, `{"dataframe_split": {"columns": [...], "data": [[...]]}}`, with a `Bearer` token in the `Authorization` header and a timeout of 30 seconds. The twelve fields, in this order, are all numbers (double), and **all twelve are required**:

1. `filing_status` (required)
2. `wages_amt` (required)
3. `taxable_interest_amt` (required)
4. `other_income_amt` (required)
5. `total_income` (required)
6. `agi_amt` (required)
7. `deduction_amt` (required)
8. `deduction_missing` (required)
9. `total_tax_amt` (required)
10. `withholding_amt` (required)
11. `tax_to_agi` (required)
12. `deduction_to_agi` (required)

## Back on success

Status code **200**. The score is the first value in the response's `predictions` list (`response.json()["predictions"][0]`), and it is `yes` or `no`. `get_score` returns that value. The score is a relative risk indicator, not a finding about a taxpayer.

## Back on failure

`get_score` returns `"no score now"` (`NO_SCORE`) in each of these cases, and never hangs or raises an error:

* **Refused call:** status code **401** or **403** (a wrong or missing token).
* **Bad request:** status code **400** (or another 4xx), as when a required field is left out.
* **No answer in time:** no status code; the call times out after 30 seconds (`requests.exceptions.Timeout`).
