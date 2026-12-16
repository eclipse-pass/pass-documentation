# Operations/Production - Data Loaders
This section describes how the [Data Loaders](../../developer-documentation/data-loaders) are implemented in the JHU AWS
production environment.

## Journal Data Loader

* **AWS Batch:** The Journal Loader is executed as a batch job using AWS Batch. The Journal Loader batch job retrieves, 
processes, and uploads journal data to the PASS system.
* **ECS:** The batch job is executed in ECS Fargate within AWS. The environment is 
deployed in the main VPC.
* **EventBridge:** AWS EventBridge is used to schedule the execution of the Journal Loader job.

## Grant Data Loader

* **AWS Batch:** The Grant Loader is executed as a batch job using AWS Batch. The Grant Loader batch job pulls grant data
from the JHU grant management databases that is used by Johns Hopkins University.
* **ECS:** The batch job is executed in ECS Fargate within AWS. The environment is
deployed in the main VPC and JHU connected VPC.
* **S3:** The configuration of the Grant Loader is persisted in S3 buckets. The policy information `policy.properties` and
`grant_update_timestamps` are stored in a S3 bucket.
* **EventBridge:** AWS EventBridge is used to schedule the execution of the Grant Loader job. The target of the schedule is 
a Step Function which breaks out the pulling and loading of data into separate steps. It also defines functionality for
retrying failed loads with a certain number of attempts and interval wait time.

## NIHMS Data Loader

* **AWS Batch:** The NIHMS Loader is executed as a batch job using AWS Batch. It logs in to NIHMS, downloads the
manuscripts of the institution from the NIHMS institutional monitor, and updates and creates submissions.
* **ECS:** The batch job is executed in ECS Fargate within AWS. The environment is
deployed in the main VPC.
* **EventBridge:** AWS EventBridge is used to schedule the execution of the NIHMS Loader job.
* **Systems Manager Parameter Store:** The eRA Commons credentials used to log in to NIHMS, the ID of the NIHMS
repository and the PASS Core credentials are read from the parameter store. The task role of the batch job must be
allowed to read and decrypt these parameters.

### NIHMS Login Credentials

The NIHMS Data Loader logs in to NIHMS with an eRA Commons account to download the data of the
[NIHMS institutional monitor](https://www.nihms.nih.gov/institution/). There is no API token to obtain or refresh.

See this page for instructions on creating a User Account with NIH/eRACommons:
[Create Commons Account](https://www.era.nih.gov/erahelp/ams_new/Content/Create_Accounts/Create_User_Accts/Create_Acct_External.htm)

* System Owner: The system owner is the NIH, but account management is delegated to a University’s Office of Sponsored
Research. In JHU’s case, this is: [Johns Hopkins University Research Administration](https://jhura.jhu.edu/). For any 
other university setting up their own NIHMS data loader, it will be the Office of Sponsored Research that creates the 
account.

* Account Setup: In the case of JHU, the account needs to be set up by [JHU Research Administration](https://jhura.jhu.edu/).
They will need to have the following permissions in order to create an account: SO, AO, AA, or BO and they cannot be 
affiliated with more than one institution.

* Account Requirements: The account must be able to open the institutional monitor of the institution after logging in
to [NIHMS](https://www.nihms.nih.gov/login/) with the eRA Commons option. It must sign in with a user name and password
only. The NIHMS Data Loader cannot answer a request for a second factor.

If any modifications to the account need to be made, such as changing the associated email with the account, it will
need to be done via the eRA administrator.

The credentials are stored as `SecureString` parameters in the AWS Systems Manager Parameter Store:

| Parameter                            | Value                                  |
|:-------------------------------------|:---------------------------------------|
| `/config/pass-nihms/NIHMS_USER`      | The eRA Commons login username         |
| `/config/pass-nihms/NIHMS_PASSWORD`  | The eRA Commons login password         |
| `/config/pass-nihms/NIHMS_REPO_ID`   | The ID of the NIHMS repository in PASS |

The batch job loads them by setting the `SPRING_CONFIG_IMPORT` environment variable to
`aws-parameterstore:/config/pass-core-client/;aws-parameterstore:/config/pass-nihms/`.

When the password of the eRA Commons account is changed, update the `NIHMS_PASSWORD` parameter. The next run of the
NIHMS Data Loader uses the new value.

The parameters `NIHMS_API_INST`, `NIHMS_API_IPF` and `NIHMS_API_TOKEN`, and the scheduled job that ran the
`pass-nihms-token-refresh` image, were used with the retired NIH Public Access Compliance Monitor (PACM) and are no
longer needed.

### NIHMS Login Failures

If the NIHMS Data Loader cannot log in, the batch job fails and the log names the page where the login stopped. The
usual causes are an expired or changed password, an account that now requires a second factor, or a change to the NIH
sign-in pages. While the cause is being fixed, the CSV can be downloaded from the institutional monitor in a browser and
loaded by running the NIHMS Data Loader with the `-f` option.

More information regarding the NIHMS Loader can be found in the [Developer Documentation NIHMS Loader section](../../developer-documentation/data-loaders/nihms-loader.md)
