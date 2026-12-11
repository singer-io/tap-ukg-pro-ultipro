# tap-ukg-pro-ultipro

This is a [Singer](https://singer.io) tap that produces JSON-formatted data
following the [Singer
spec](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md).

This tap:

- Pulls raw data from the [UKG PRO HCM API].
- Extracts the following resources:
    - [company_details](https://developer.ukg.com/hcm/reference/companydetails_getcompanydetails)
    - [earnings](https://developer.ukg.com/hcm/reference/get_configuration-v1-earnings)
    - [insurance_rates](https://developer.ukg.com/hcm/reference/insrate_getinsrate)
    - [job_groups](https://developer.ukg.com/hcm/reference/jobgroup_get)
    - [jobs](https://developer.ukg.com/hcm/reference/getjobslist)
    - [locations](https://developer.ukg.com/hcm/reference/getlocationslist)
    - [option_rates](https://developer.ukg.com/hcm/reference/get_configuration-v1-option-rate)
    - [organization_reporting_category](https://developer.ukg.com/hcm/reference/get_configuration-v1-organization-reporting-category)
    - [position_reports](https://developer.ukg.com/hcm/reference/positionreport_get)
    - [positions](https://developer.ukg.com/hcm/reference/get_configuration-v1-positions)
    - [shift_codes](https://developer.ukg.com/hcm/reference/get_configuration-v1-shift-codes)
    - [tax_groups](https://developer.ukg.com/hcm/reference/get_configuration-v1-tax-groups)
    - [user_profile_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-user-profile-details)
    - [org_levels](https://developer.ukg.com/hcm/reference/getorg-levelslist)
    - [award_type](https://developer.ukg.com/hcm/reference/getawardtypelist)
    - [career_provider](https://developer.ukg.com/hcm/reference/getcareerproviderlist)
    - [earnings_history_base_elements](https://developer.ukg.com/hcm/reference/earningshistory_getinsrate)
    - [direct_deposits](https://developer.ukg.com/hcm/reference/get_payroll-v1-direct-deposit)
    - [general_ledgers](https://developer.ukg.com/hcm/reference/generalledgerrundetailsv2_get)
    - [pay_register](https://developer.ukg.com/hcm/reference/payregister_get)
    - [pay_group_payperiods](https://developer.ukg.com/hcm/reference/paygrouppayperiod_getpaygrouppayperiod)
    - [payroll_deductions_history](https://developer.ukg.com/hcm/reference/payrolldeductionshistory_get)
    - [compensation_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-compensation-details)
    - [employee_changes](https://developer.ukg.com/hcm/reference/employeechanges_get_all)
    - [employee_cobra_details](https://developer.ukg.com/hcm/reference/employeecobradetails_get)
    - [contacts](https://developer.ukg.com/hcm/reference/get_personnel-v1-contacts)
    - [employee_contract_details](https://developer.ukg.com/hcm/reference/employeecontract_get)
    - [employee_demographic_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-employee-demographic-details)
    - [employee_education](https://developer.ukg.com/hcm/reference/employeeeducation_get)
    - [employee_extended_elements](https://developer.ukg.com/hcm/reference/employeeextendedelements_get)
    - [employee_job_history_details](https://developer.ukg.com/hcm/reference/employeejobhistorydetail_get)
    - [employee_multiple_jobs](https://developer.ukg.com/hcm/reference/get_personnel-v1-empl-multiple-jobs)
    - [employee_multi_phone_numbers](https://developer.ukg.com/hcm/reference/employeemultiphonenumbers_get)
    - [employee_multi_positions](https://developer.ukg.com/hcm/reference/empmultiplepositions_get)
    - [national_documents](https://developer.ukg.com/hcm/reference/nationaldocument_get)
    - [employee_supervisor_details](https://developer.ukg.com/hcm/reference/employeesupervisordetails_get)
    - [employee_status](https://developer.ukg.com/hcm/reference/kronosemployeestatus_get)
    - [employment_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-employment-details)
    - [employee_global_banks](https://developer.ukg.com/hcm/reference/employeeglobalbank_get)
    - [employee_global_localization_elements](https://developer.ukg.com/hcm/reference/empgloballocalizationelement_get)
    - [employee_pay_deduction_elements](https://developer.ukg.com/hcm/reference/employeepaydeductionelement_get)
    - [dependent_deductions](https://developer.ukg.com/hcm/reference/dependentdeductions_get)
    - [person_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-person-details)
    - [pto_plans](https://developer.ukg.com/hcm/reference/get_personnel-v1-pto-plans)
    - [employee_user_defined_fields](https://developer.ukg.com/hcm/reference/get_personnel-v1-user-defined-fields)
    - [employee_security_user_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-employee-security-user-details)
    - [roles](https://developer.ukg.com/hcm/reference/get_configuration-v1-roles)
    - [user_details](https://developer.ukg.com/hcm/reference/userdetails_getuserdetails)

- Outputs the schema for each resource
- Incrementally pulls data based on the input state

## Streams

Incremental streams: the tap keeps the records whose replication key is on or after the bookmark
(or `start_date` when there is no bookmark), except `employee_changes`, which sends the bookmark
(or `start_date`) to the API as `startDate` and does not filter records client-side. The bookmark
moves only after every page has been read. `earnings_history_base_elements` and
`payroll_deductions_history` request one `payDate` day at a time instead, starting at UTC midnight of the bookmark day.

Streams listed with `Primary keys: []` (`earnings_history_base_elements`, `employee_education`, `employee_multi_positions`, `employee_status`, `general_ledgers`, `pay_register`, `insurance_rates`) have no unique
row identifier in the API response. A target that merges on a primary key cannot de-duplicate
them, so each run appends its rows unless the destination table is replaced or truncated first.

**[company_details](https://developer.ukg.com/hcm/reference/companydetails_getcompanydetails)**
- Primary keys: ['companyId']
- Replication strategy: FULL_TABLE

**[earnings](https://developer.ukg.com/hcm/reference/get_configuration-v1-earnings)**
- Primary keys: ['earningCode']
- Replication strategy: FULL_TABLE

**[insurance_rates](https://developer.ukg.com/hcm/reference/insrate_getinsrate)**
- Primary keys: []
- Replication strategy: FULL_TABLE

**[job_groups](https://developer.ukg.com/hcm/reference/jobgroup_get)**
- Primary keys: ['jobGroupCode']
- Replication strategy: FULL_TABLE

**[jobs](https://developer.ukg.com/hcm/reference/getjobslist)**
- Primary keys: ['jobCode']
- Replication strategy: FULL_TABLE

**[locations](https://developer.ukg.com/hcm/reference/getlocationslist)**
- Primary keys: ['locationCode']
- Replication strategy: FULL_TABLE

**[option_rates](https://developer.ukg.com/hcm/reference/get_configuration-v1-option-rate)**
- Primary keys: ['benefitOption', 'deductionCode', 'effectiveDate']
- Replication strategy: FULL_TABLE

**[organization_reporting_category](https://developer.ukg.com/hcm/reference/get_configuration-v1-organization-reporting-category)**
- Primary keys: ['code']
- Replication strategy: FULL_TABLE

**[position_reports](https://developer.ukg.com/hcm/reference/positionreport_get)**
- Primary keys: ['positionCode']
- Replication strategy: INCREMENTAL
- Replication key: dateTimeChanged

**[positions](https://developer.ukg.com/hcm/reference/get_configuration-v1-positions)**
- Primary keys: ['integrationRecordId']
- Replication strategy: INCREMENTAL
- Replication key: dateTimeChanged

**[shift_codes](https://developer.ukg.com/hcm/reference/get_configuration-v1-shift-codes)**
- Primary keys: ['shiftCode']
- Replication strategy: FULL_TABLE

**[tax_groups](https://developer.ukg.com/hcm/reference/get_configuration-v1-tax-groups)**
- Primary keys: ['taxCalcGroupIdCode']
- Replication strategy: FULL_TABLE

**[user_profile_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-user-profile-details)**
- Primary keys: ['userId', 'roleId']
- Replication strategy: FULL_TABLE

**[org_levels](https://developer.ukg.com/hcm/reference/getorg-levelslist)**
- Primary keys: ['code', 'level']
- Replication strategy: FULL_TABLE

**[award_type](https://developer.ukg.com/hcm/reference/getawardtypelist)**
- Primary keys: ['code']
- Replication strategy: FULL_TABLE

**[career_provider](https://developer.ukg.com/hcm/reference/getcareerproviderlist)**
- Primary keys: ['code']
- Replication strategy: FULL_TABLE

**[earnings_history_base_elements](https://developer.ukg.com/hcm/reference/earningshistory_getinsrate)**
- Primary keys: []
- Replication strategy: INCREMENTAL
- Replication key: payDate
- One `payDate=YYYY-MM-DD` request series per day, from the UTC day of the bookmark (or `start_date`) to today.
  The bookmark day (plus `lookback_days` earlier days, if set) is sent again on every run. Because this stream has no primary key, the target cannot de-duplicate records. Replace each affected `payDate` partition before loading its newly extracted records.
  
**[direct_deposits](https://developer.ukg.com/hcm/reference/get_payroll-v1-direct-deposit)**
- Primary keys: ['accountRecordId']
- Replication strategy: FULL_TABLE

**[general_ledgers](https://developer.ukg.com/hcm/reference/generalledgerrundetailsv2_get)**
- Primary keys: []
- Replication strategy: FULL_TABLE

**[pay_register](https://developer.ukg.com/hcm/reference/payregister_get)**
- Primary keys: []
- Replication strategy: FULL_TABLE

**[pay_group_payperiods](https://developer.ukg.com/hcm/reference/paygrouppayperiod_getpaygrouppayperiod)**
- Primary keys: ['payPeriodId']
- Replication strategy: INCREMENTAL
- Replication key: dateTimeChanged

**[payroll_deductions_history](https://developer.ukg.com/hcm/reference/payrolldeductionshistory_get)**
- Primary keys: ['recordId']
- Replication strategy: INCREMENTAL
- Replication key: payDate
- One `payDate=YYYY-MM-DD` request series per day, from the UTC day of the bookmark (or `start_date`) to today.
  The bookmark day is re-read on every run, along with the preceding `lookback_days` (if configured). Use `recordId` as the target-side upserts or deduplication.

**[compensation_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-compensation-details)**
- Primary keys: ['companyID', 'employeeID']
- Replication strategy: FULL_TABLE

**[employee_changes](https://developer.ukg.com/hcm/reference/employeechanges_get_all)**
- Primary keys: ['employeeId', 'companyId']
- Replication strategy: INCREMENTAL
- Replication key: emplStatusStartDate
- Every request sends explicit `startDate` / `endDate` (the API's implicit "since the last call"
  window is never used, including by discovery). `endDate` is captured once per run. The first run
  uses the `start_date` config value as `startDate`; later runs use the previous bookmark as
  `startDate` (no overlap), and records are not filtered client-side. The bookmark is the greatest
  `emplStatusStartDate`, capped at the run's `endDate`, and is saved only after every page is read.
- Known limitation: `emplStatusStartDate` is an employment-status date, not a documented
  modification timestamp, so changes to other fields may not advance the bookmark and rows can be
  re-sent. The UKG documentation does not state whether the `startDate` / `endDate` window is
  inclusive or captures every change in it, so the bookmark is not moved to `endDate`. Load with
  an upsert on the primary key.

**[employee_cobra_details](https://developer.ukg.com/hcm/reference/employeecobradetails_get)**
- Primary keys: ['personID']
- Replication strategy: FULL_TABLE

**[contacts](https://developer.ukg.com/hcm/reference/get_personnel-v1-contacts)**
- Primary keys: ['contactId']
- Replication strategy: FULL_TABLE

**[employee_contract_details](https://developer.ukg.com/hcm/reference/employeecontract_get)**
- Primary keys: ['employeeId', 'contractNumber']
- Replication strategy: INCREMENTAL
- Replication key: rowLastChanged

**[employee_demographic_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-employee-demographic-details)**
- Primary keys: ['employeeId']
- Replication strategy: FULL_TABLE

**[employee_education](https://developer.ukg.com/hcm/reference/employeeeducation_get)**
- Primary keys: []
- Replication strategy: FULL_TABLE

**[employee_extended_elements](https://developer.ukg.com/hcm/reference/employeeextendedelements_get)**
- Primary keys: ['personID']
- Replication strategy: INCREMENTAL
- Replication key: dateTimeChanged

**[employee_job_history_details](https://developer.ukg.com/hcm/reference/employeejobhistorydetail_get)**
- Primary keys: ['systemId']
- Replication strategy: FULL_TABLE

**[employee_multiple_jobs](https://developer.ukg.com/hcm/reference/get_personnel-v1-empl-multiple-jobs)**
- Primary keys: ['employeeId', 'jobCode', 'companyId']
- Replication strategy: FULL_TABLE

**[employee_multi_phone_numbers](https://developer.ukg.com/hcm/reference/employeemultiphonenumbers_get)**
- Primary keys: ['employeeId', 'auditKey']
- Replication strategy: FULL_TABLE

**[employee_multi_positions](https://developer.ukg.com/hcm/reference/empmultiplepositions_get)**
- Primary keys: []
- Replication strategy: FULL_TABLE

**[national_documents](https://developer.ukg.com/hcm/reference/nationaldocument_get)**
- Primary keys: ['employeeId', 'nationalDocumentId']
- Replication strategy: FULL_TABLE

**[employee_supervisor_details](https://developer.ukg.com/hcm/reference/employeesupervisordetails_get)**
- Primary keys: ['employeeID', 'companyID']
- Replication strategy: FULL_TABLE

**[employee_status](https://developer.ukg.com/hcm/reference/kronosemployeestatus_get)**
- Primary keys: []
- Replication strategy: FULL_TABLE

**[employment_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-employment-details)**
- Primary keys: ['companyID', 'employeeID']
- Replication strategy: INCREMENTAL
- Replication key: dateTimeChanged

**[employee_global_banks](https://developer.ukg.com/hcm/reference/employeeglobalbank_get)**
- Primary keys: ['bankId', 'employeeId']
- Replication strategy: FULL_TABLE

**[employee_global_localization_elements](https://developer.ukg.com/hcm/reference/empgloballocalizationelement_get)**
- Primary keys: ['employeeId', 'fieldId']
- Replication strategy: FULL_TABLE (the endpoint has no modified timestamp, only `created` and `effective`)

**[employee_pay_deduction_elements](https://developer.ukg.com/hcm/reference/employeepaydeductionelement_get)**
- Primary keys: ['employeeId', 'payDeductionId']
- Replication strategy: INCREMENTAL
- Replication key: modifiedDate

**[dependent_deductions](https://developer.ukg.com/hcm/reference/dependentdeductions_get)**
- Primary keys: ['systemID']
- Replication strategy: INCREMENTAL
- Replication key: dateTimeChanged

**[person_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-person-details)**
- Primary keys: ['personId']
- Replication strategy: INCREMENTAL
- Replication key: datetimeChanged

**[pto_plans](https://developer.ukg.com/hcm/reference/get_personnel-v1-pto-plans)**
- Primary keys: ['employeeId', 'companyId', 'ptoPlan']
- Replication strategy: FULL_TABLE

**[employee_user_defined_fields](https://developer.ukg.com/hcm/reference/get_personnel-v1-user-defined-fields)**
- Primary keys: ['employeeId']
- Replication strategy: FULL_TABLE

**[employee_security_user_details](https://developer.ukg.com/hcm/reference/get_personnel-v1-employee-security-user-details)**
- Primary keys: ['userID']
- Replication strategy: FULL_TABLE

**[roles](https://developer.ukg.com/hcm/reference/get_configuration-v1-roles)**
- Primary keys: ['rolID']
- Replication strategy: FULL_TABLE

**[user_details](https://developer.ukg.com/hcm/reference/userdetails_getuserdetails)**
- Primary keys: ['userId']
- Replication strategy: FULL_TABLE


## Authentication

The tap uses HTTP Basic authentication together with the UKG Pro customer API key.

| Config key | Description |
|---|---|
| `username` | Web service account user name |
| `password` | Web service account password |
| `api_key` | User API key of the web service account, sent as the `US-Customer-Api-Key` header |
| `hostname` | Host of your UKG Pro tenant, for example `servicet.ultipro.com`. Must be a subdomain of `ultipro.com`, `ultipro.ca` or `ukg.com`, with no port, path or credentials (an `https://` prefix is accepted; `http://` is rejected) |
| `start_date` | Default start date (RFC 3339) for incremental streams. For `employee_changes` it is the initial `startDate` sent to the API on the first run (use `2000-01-01T00:00:00Z` for full history); later runs use the bookmark |


## Quick Start

1. Install

    Clone this repository, and then install using setup.py. We recommend using a virtualenv:

    ```bash
    > virtualenv -p python3 venv
    > source venv/bin/activate
    > python setup.py install
    OR
    > cd .../tap-ukg-pro-ultipro
    > pip install -e .
    ```
2. Dependent libraries. The following dependent libraries were installed.
    ```bash
    > pip install singer-python
    > pip install target-stitch
    > pip install target-json

    ```
    - [singer-tools](https://github.com/singer-io/singer-tools)
    - [target-stitch](https://github.com/singer-io/target-stitch)

3. Create your tap's `config.json` file.  The tap config file for this tap should include these entries:
   - `username`, `password` (string, required) - web service account credentials
   - `api_key` (string, required) - user API key of the web service account (sent as `US-Customer-Api-Key`)
   - `hostname` (string, required) - UKG Pro tenant host (for example `servicet.ultipro.com`)
   - `start_date` (string, required) - the default value to use if no bookmark exists for an endpoint (rfc3339 date string)
   - `user_agent` (string, optional): Process and email for API logging purposes. Example: `tap-ukg_pro_ultipro <api_user_email@your_company.com>`
   - `request_timeout` (integer, optional): Max time in seconds for request to wait for response. Default: `300`
   - `lookback_days` (integer, optional): For `earnings_history_base_elements` and `payroll_deductions_history`, also re-read this many days before the bookmark to pick up late or retroactive records. The lookback never moves the extraction start earlier than `start_date`. Default: `0`

    ```json
    {
        "username": "<USERNAME>",
        "password": "<PASSWORD>",
        "api_key": "<USER_API_KEY>",
        "hostname": "<TENANT_HOSTNAME>",
        "start_date": "2019-01-01T00:00:00Z",
        "user_agent": "tap-ukg_pro_ultipro <api_user_email@your_company.com>",
        "request_timeout": 300
    }

    ```
    Optionally, also create a `state.json` file. `currently_syncing` is an optional attribute used for identifying the last object to be synced in case the job is interrupted mid-stream. The next run would begin where the last job left off.

    ```json
    {
        "currently_syncing": "dummy_stream1",
        "bookmarks": {
            "dummy_stream1": {"dummy_replication_key": "2019-09-27T22:34:39.000000Z"},
            "employee_changes": {"emplStatusStartDate": "2025-11-29T00:00:00.000000Z"}
        }
    }
    ```

4. Run the Tap in Discovery Mode
    This creates a catalog.json for selecting objects/fields to integrate:
    ```bash
    tap-ukg-pro-ultipro --config config.json --discover > catalog.json
    ```
   See the Singer docs on discovery mode
   [here](https://github.com/singer-io/getting-started/blob/master/docs/DISCOVERY_MODE.md#discovery-mode).

5. Run the Tap in Sync Mode (with catalog) and [write out to state file](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#running-a-singer-tap-with-a-singer-target)

    For Sync mode:
    ```bash
    > tap-ukg-pro-ultipro --config tap_config.json --catalog catalog.json > state.json
    > tail -1 state.json > state.json.tmp && mv state.json.tmp state.json
    ```
    To load to json files to verify outputs:
    ```bash
    > tap-ukg-pro-ultipro --config tap_config.json --catalog catalog.json | target-json > state.json
    > tail -1 state.json > state.json.tmp && mv state.json.tmp state.json
    ```
    To pseudo-load to [Stitch Import API](https://github.com/singer-io/target-stitch) with dry run:
    ```bash
    > tap-ukg-pro-ultipro --config tap_config.json --catalog catalog.json | target-stitch --config target_config.json --dry-run > state.json
    > tail -1 state.json > state.json.tmp && mv state.json.tmp state.json
    ```

6. Test the Tap
    While developing the UKG Pro tap, the following utilities were run in accordance with Singer.io best practices:
    Pylint to improve [code quality](https://github.com/singer-io/getting-started/blob/master/docs/BEST_PRACTICES.md#code-quality):
    ```bash
    > pylint tap_ukg_pro_ultipro -d missing-docstring -d logging-format-interpolation -d too-many-locals -d too-many-arguments
    ```
    Pylint test resulted in the following score:
    ```bash
    Your code has been rated at 9.67/10
    ```

    To [check the tap](https://github.com/singer-io/singer-tools#singer-check-tap) and verify working:
    ```bash
    > tap_ukg_pro_ultipro --config tap_config.json --catalog catalog.json | singer-check-tap > state.json
    > tail -1 state.json > state.json.tmp && mv state.json.tmp state.json
    ```

    #### Unit Tests

    From the repository root, install the development dependencies in your virtual environment. Then run the unit tests with the same directory selection used in [continuous integration](.circleci/config.yml).

    ```bash
    python -m pip install -e '.[dev]'
    python -m pytest --verbose tests/unittests
    ```

    These tests use simulated responses and run without a UKG account or network connection once dependencies are installed. The top-level `tests/test_*.py` files are integration tests for a configured UKG tenant and the separate `tap_tester` package.
---

Copyright &copy; 2019 Stitch
