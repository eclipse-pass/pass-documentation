# NIHMS Loader

The NIH Manuscript Submission Loader (NIHMS Loader) downloads the status of an institution's manuscripts from the NIH Manuscript Submission system (NIHMS) and loads it into PASS.

## Summary

The NIHMS Loader is a module contained in [Pass-Support](https://github.com/eclipse-pass/pass-support). It is a single Java command line tool that runs in two steps:

* **Harvest**: logs in to NIHMS with an eRA Commons account and downloads a CSV of the institution's manuscripts from the [NIHMS institutional monitor](https://www.nihms.nih.gov/institution/).
* **Transform and load**: compares each manuscript in the CSV with the data in PASS, and then adds or updates `Submission`, `Publication`, `RepositoryCopy`, and `Deposit`.

The institutional monitor replaces the NIH Public Access Compliance Monitor (PACM), which the NIHMS Loader used before NIH retired it. See [Differences from PACM](#differences-from-pacm) for what changed.

## Knowledge Needed / Skills Inventory

* Development of the NIHMS Loader
  * Programming in Java
  * Basic understanding of NIHMS and PMC data
  * HTTP, HTML forms and cookies
* Running the NIHMS Loader
  * CLI commands

## Technologies Utilized

* [Docker](https://www.docker.com/products/docker-desktop/)
* [Java 17+](https://www.oracle.com/java/technologies/downloads/)
* [Spring Boot](https://spring.io/projects/spring-boot)

## Technical Deep Dive

### Prerequisites

The following are required to run the NIHMS Loader:

* Java 17+
* The latest [docker image](https://github.com/eclipse-pass/pass-support/pkgs/container/pass-nihms-loader), or the latest [pass-support release](https://github.com/eclipse-pass/pass-support/releases) compiled to produce the `pass-nihms-loader-<version>-exec.jar` of the `pass-nihms-loader` module.
* An eRA Commons account that can open the NIHMS institutional monitor for your institution and signs in with a user name and password only. See [Institution Configuration](#next-step--institution-configuration).
* A running PASS with a `Repository` for NIHMS, and the `Grant` data of your institution loaded. A manuscript is only loaded when one of its grants is in PASS.

### The institutional monitor CSV

The CSV has one row for each manuscript, identified by its NIHMS ID. The NIHMS Loader requires the columns below and ignores the others.

| Column                      | Use                                                                                                                                                                   |
|:----------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `NIHMSID`                   | NIHMS ID without the `NIHMS` prefix. Matched against the `depositStatusRef` of a PASS `Deposit`, and added to the `externalIds` of the `RepositoryCopy`.                |
| `PMID`                      | Used to find or create the `Publication`. Empty until NIH assigns a PMID.                                                                                             |
| `PMCID`                     | PMC ID without the `PMC` prefix. Added to the `externalIds` of the `RepositoryCopy` and used for its `accessUrl`.                                                       |
| `manuscript-title`          | Title of a new `Publication` when PubMed does not have a record for the PMID. Line breaks and repeated spaces in it are replaced by one space.                         |
| `current-status`            | Where the manuscript is in the NIHMS process. See [Manuscript status](#manuscript-status).                                                                             |
| `days-in-current-status`    | Number of days the manuscript has had its current status. Used to decide whether it is stalled.                                                                        |
| `submission-date`           | The `submittedDate` of a `Submission` that the NIHMS Loader marks as submitted. When the column is empty, the `submittedDate` is left empty.                          |
| `initial-approval-date`     | When present, the `RepositoryCopy` is in progress.                                                                                                                    |
| `tagging-completion-date`   | When present, the `RepositoryCopy` is in progress.                                                                                                                    |
| `grant-project-employee-id` | The grants of the manuscript separated by <code>&#124;</code>, for example <code>R01 NS124084&#124;R01 NS127344</code>. Each grant is processed as a separate record. |

The file is rejected if one of these columns is missing. A row that cannot be read, for example because its status is not known to the NIHMS Loader, is logged as a failure and the rest of the file is still loaded. A manuscript whose status is `Withdrawn from PMC`, or that has no status, is not loaded: it is logged and counted as skipped.

### Manuscript status

The `current-status` column decides the status of the `RepositoryCopy`, and of the `Deposit` when the manuscript was deposited through PASS.

| `current-status`                                                                                                                                                                                            | `RepositoryCopy.copyStatus`                                                                    | `Deposit.depositStatus` |
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------|:------------------------|
| Available in PMC<br>Under embargo in PMC (PMCID Assigned)                                                                                                                                                   | `complete`                                                                                     | `accepted`              |
| Submitter's Action Requested Prior to File Upload<br>Submitter's File(s) Requested<br>Submitter's Initial Approval or Designation of Reviewer Requested | Not submitted yet, see the notes. A `RepositoryCopy` that exists is `stalled` after 30 days in the status, and `accepted` before that | `submitted` |
| Reviewer's Initial Approval Requested<br>Reviewer's Final Approval Requested<br>Reviewer's Approval of the Submission Statement Requested<br>Reviewer's File(s) Requested<br>Submitter's Action Requested Following Reviewer's Rejection of Initial Submission | `stalled` after 30 days in the status, before that as the next row | `submitted` |
| NIHMS Submission Review and File Preparation<br>NIHMS Conversion to PMC Documents<br>NIHMS Review of PMC Documents<br>NIHMS Revision of PMC Documents Following Reviewer's Rejection<br>NLM Verification of Journal Information<br>Pending Final Citation Data<br>Sent to PMC | `in-progress` if there is an initial approval or tagging completion date, otherwise `accepted` | `submitted`             |
| Manuscript Removed from Processing                                                                                                                                                                          | `rejected`                                                                                     | `rejected`              |

Notes:

* **Stalled is a PASS definition.** NIH does not flag stalled manuscripts in the CSV. PASS treats a manuscript as stalled when NIHMS has been waiting on the submitter or reviewer for at least `nihmsetl.stalled.days` days. A stalled manuscript becomes in progress again once the person has acted.
* A `RepositoryCopy` that is `complete` is never changed to another status.
* A manuscript removed from processing never creates anything in PASS. It only updates a manuscript that is already in PASS.
* **A manuscript that is not submitted yet never creates anything in PASS.** The submitter has started the manuscript in NIHMS and has not finished submitting it, and the CSV has no `submission-date` for it. The record is skipped unless PASS already has a `RepositoryCopy` for the publication in the NIHMS repository, or a `Deposit` with the NIHMS ID. A `RepositoryCopy` and `Submission` that exist are updated, and no `Publication`, `RepositoryCopy` or `Submission` is created.

### How a record is matched to PASS

Each manuscript and grant combination is processed as follows:

1. The `Grant` is looked up by award number. If the grant is not in PASS the record is skipped. This is expected for grants of other institutions listed on the same manuscript.
2. The `Publication` is looked up by PMID. A `Deposit` whose `depositStatusRef` is `nihms-id:<NIHMSID>` is also looked up, which finds manuscripts that were deposited through PASS. The status of the `Deposit` is updated, and its publication is used when none was found by PMID. A `Deposit` that belongs to another publication than the one with the PMID is logged and left as it is. If the publication is still not found, the DOI is retrieved from the [NCBI Entrez API](https://www.ncbi.nlm.nih.gov/books/NBK25497/) and the `Publication` is looked up by DOI. Otherwise a new `Publication` is created.
3. A manuscript **without a PMID** is only processed when a PASS `Deposit` has its NIHMS ID. Otherwise the record is skipped, and it is loaded by a later run once NIH has assigned the PMID.
4. The `RepositoryCopy` of the publication in the NIHMS repository is created or updated with the NIHMS ID, the PMC ID and the status.
5. The `Submission` of the publication by the PI of the grant is updated. If there is none, the submission of the matched `Deposit` is used, and otherwise a new `Submission` is created with the PI as submitter. The grant is added to the submission if it is missing. A `Submission`, `RepositoryCopy` or `Deposit` is only written to PASS when the record changes it, so loading the same file again changes nothing.

Records that are skipped or fail are counted in the log at the end of the run: `40 records were processed: 34 loaded, 5 skipped, 1 failed.`

A manuscript that is complete and has a PMC ID is recorded in a cache file in `nihmsetl.cache.dir`, and is not processed again by later runs. This only has an effect when that directory is on storage that survives between runs.

### Differences from PACM

* The institutional monitor only lists manuscripts that were **submitted to NIHMS**. Papers that were never submitted, which PACM listed as non-compliant, are not in the data, so the NIHMS Loader no longer creates `manuscript-required` submissions for them. Papers that a publisher deposited directly in PMC are not in the data either.
* There is one CSV with a status column, in place of separate compliant, non-compliant and in-process files.
* A manuscript appears before NIH assigns a PMID.
* There is no API token. The NIHMS Loader logs in with an eRA Commons user name and password.

### Configuration

The NIHMS Loader is a Spring Boot application, so it can be configured using [Spring Boot Configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.external-config). The defaults are set in the `resources/application.properties` file of the `pass-nihms-loader` module.

The following environment variables are required:

| Environment variable | Property                  | Notes                                                            |
|:---------------------|:--------------------------|:-----------------------------------------------------------------|
| `NIHMS_USER`         | `nihmsetl.login.user`     | eRA Commons user name. Not used when loading a file with `-f`.   |
| `NIHMS_PASSWORD`     | `nihmsetl.login.password` | eRA Commons password. Not used when loading a file with `-f`.    |
| `NIHMS_REPO_ID`      | `nihmsetl.repository.id`  | ID of the NIHMS `Repository` in PASS.                            |
| `PASS_CORE_URL`      | `pass.client.url`         | URL of PASS Core.                                                |
| `PASS_CORE_USER`     | `pass.client.user`        | PASS Core backend user.                                          |
| `PASS_CORE_PASSWORD` | `pass.client.password`    | PASS Core backend password.                                      |

The values can also be loaded from the AWS Systems Manager Parameter Store by setting `SPRING_CONFIG_IMPORT`, for example to `aws-parameterstore:/config/pass-core-client/;aws-parameterstore:/config/pass-nihms/`. A parameter named `/config/pass-nihms/NIHMS_PASSWORD` then provides `NIHMS_PASSWORD`. When the Parameter Store is not used and the loader does not run in AWS, set `SPRING_CLOUD_AWS_PARAMETERSTORE_ENABLED=false`.

The full set of properties:

| Property                         | Default Value                                         | Notes                                                                                                                                        |
|:---------------------------------|:------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------|
| nihmsetl.data.dir                | /data/nihmsloader/data                                | Directory the CSV is downloaded to. Created if it does not exist.                                                                            |
| nihmsetl.cache.dir               | ${nihmsetl.data.dir}/cache                            | Directory of the cache of completed manuscripts. Keep it on storage that survives between runs to avoid re-processing completed manuscripts. |
| nihmsetl.login.user              | ${NIHMS_USER}                                         | eRA Commons user name.                                                                                                                       |
| nihmsetl.login.password          | ${NIHMS_PASSWORD}                                     | eRA Commons password.                                                                                                                        |
| nihmsetl.login.url               | https://www.nihms.nih.gov/login/                      | The NIHMS login page. The default should not change.                                                                                         |
| nihmsetl.login.form-action       | /siteminderagent/forms/login.fcc                      | Where the NIH Login form is posted. The NIH Login page sets this with JavaScript. The default should not change.                             |
| nihmsetl.api.url                 | https://www.nihms.nih.gov/api/institution/manuscript/ | The institutional monitor download. The default should not change.                                                                           |
| nihmsetl.api.referer             | https://www.nihms.nih.gov/institution/                | The institutional monitor page, sent as the referer of the download. The default should not change.                                          |
| nihmsetl.http.read-timeout-ms    | 120000                                                | Time allowed for NIHMS to respond.                                                                                                           |
| nihmsetl.http.connect-timeout-ms | 30000                                                 | Time allowed for establishing a connection.                                                                                                  |
| nihmsetl.harvest.months          | 3                                                     | Number of months of NIHMS activity to download, counting back from today. Can be set for one run with the `-m` option.                       |
| nihmsetl.harvest.batch-months    | 2                                                     | The most months of activity to download in one request. The months to harvest are downloaded in batches of this size. Can be set for one run with the `-b` option.|
| nihmsetl.stalled.days            | 30                                                    | Number of days NIHMS waits on the submitter or reviewer before the `RepositoryCopy` is `stalled`.                                            |
| nihmsetl.repository.id           | ${NIHMS_REPO_ID}                                      | ID of the NIHMS `Repository` in PASS.                                                                                                        |
| nihmsetl.pmcurl.template         | https://www.ncbi.nlm.nih.gov/pmc/articles/%s/         | Template of the `accessUrl` of a `RepositoryCopy`, `%s` is replaced by the PMC ID.                                                           |
| pmc.entrez.service.url           | See `application.properties`                          | URL of the NCBI Entrez API used to look up the DOI and metadata of a PMID.                                                                   |
| pmid.lookup.connect-timeout-ms   | 30000                                                 | Time allowed for establishing a connection to the Entrez API.                                                                                |
| pmid.lookup.read-timeout-ms      | 30000                                                 | Time allowed for the Entrez API to respond.                                                                                                  |
| pass.client.url                  | ${PASS_CORE_URL}                                      | URL of PASS Core.                                                                                                                            |
| pass.client.user                 | ${PASS_CORE_USER}                                     | PASS Core backend user.                                                                                                                      |
| pass.client.password             | ${PASS_CORE_PASSWORD}                                 | PASS Core backend password.                                                                                                                  |

### Running the NIHMS Loader

The simplest way to run the NIHMS Loader is to set the environment variables and use the java command. Properties can also be set with [Java system properties](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html), by using the -D parameter. Note if you're running on Windows you may have to double quote the parameters, for example `"-Dnihmsetl.data.dir=C:\nihms"`.

```shell
java -jar pass-nihms-loader-exec.jar
```

This logs in to NIHMS, downloads the manuscripts with activity in the last three months to the data directory, and loads them.

The months are downloaded in batches of at most two months, so that a long period does not become one large request. With the defaults there are two batches. Each batch is saved as `nihms_monitor_<activity after>_<activity before>_<timestamp>.csv`. All of the batches are downloaded after one login, and then loaded one at a time, the batch with the oldest activity first. Once a file has been loaded it is renamed with a suffix of ".done", e.g. nihms_monitor_2026-09-01_2026-11-01_20261201104323.csv.done. The end date of a batch is the start date of the next, so a manuscript can be in two files. It has the same data in both.

The options are:

```text
-m, -harvestMonths, --harvestMonths N - Number of months of NIHMS activity to download, counting back from today.
-b, -batchMonths, --batchMonths N - The most months of NIHMS activity to download in one request.
-f, -file, --file FILE - Path of a CSV file previously downloaded from the NIHMS institutional monitor.
                         Nothing is downloaded from NIHMS and this file is loaded instead.
-h, -help, --help - Print the options.
```

So, for example, to download and load the manuscripts with activity in the last twelve months, which is useful for the first run:

```shell
java -jar pass-nihms-loader-exec.jar -m 12
```

To load a file again, or to load a file that was downloaded from the institutional monitor in a browser:

```shell
java -jar pass-nihms-loader-exec.jar -f /data/nihmsloader/data/nihms_monitor_2026-09-01_2026-11-01_20261201104323.csv.done
```

Loading the same data again is safe. Records that are already up to date in PASS are not changed.

### Running the NIHMS Loader using Docker

To run the NIHMS Loader using Docker you will also need [PASS docker](../../welcome-guide/setup-run-pass.md) running, otherwise it will fail on the transform and load step.

Once PASS Docker is running, use docker pull to get the Pass NIHMS Loader image, and be sure to replace the image tag `2.6.0-snapshot` with the version that you want to pull and run.

```shell
docker pull ghcr.io/eclipse-pass/pass-nihms-loader:2.6.0-snapshot
```

Run the docker image with the environment variables listed in [Configuration](#configuration), using the [docker -e parameter](https://docs.docker.com/reference/cli/docker/container/run/), and a volume for the data directory. Options of the NIHMS Loader are added after the image name.

```shell
docker run -e NIHMS_USER=YOUR_ERA_USER -e NIHMS_PASSWORD=YOUR_ERA_PASSWORD -e NIHMS_REPO_ID=YOUR_REPO_ID \
  -e PASS_CORE_URL=YOUR_PASS_URL -e PASS_CORE_USER=YOUR_PASS_USER -e PASS_CORE_PASSWORD=YOUR_PASS_PASSWORD \
  -e SPRING_CLOUD_AWS_PARAMETERSTORE_ENABLED=false \
  -v nihms-data:/data/nihmsloader/data \
  ghcr.io/eclipse-pass/pass-nihms-loader:2.6.0-snapshot -m 12
```

The container runs as a user that is not root, so the data directory must be writable by that user. Java options are set with the `PASS_NIHMS_LOADER_JAVA_OPTS` environment variable.

### Classes and Relationships

#### Packages

The module is a single jar. Its classes are in packages under `org.eclipse.pass.loader.nihms`:

| Package        | Contents                                                                                           |
|:---------------|:---------------------------------------------------------------------------------------------------|
| (root)         | The application: entry point, command line handling and Spring configuration.                      |
| `harvest`      | Login to NIHMS and download of the institutional monitor CSV.                                      |
| `model`        | A manuscript as read from the CSV, and its NIHMS status.                                           |
| `load`         | Reading the CSV, transforming each record to the PASS data model, and loading it into PASS.        |
| `client`       | Queries and updates of PASS through the PASS client, with lookup caches in `client.cache`.         |
| `entrez`       | Lookup of PubMed records in the NCBI Entrez API.                                                   |

#### Data Flow Overview

* **Application** (root package):
  * `NihmsLoaderCLI` is the entry point of the Spring Boot application.
  * `NihmsLoaderCLIRunner` processes the command-line arguments, runs the harvest unless a file was provided, runs the transform and load, and renames a downloaded file to ".done".
  * `NihmsLoaderConfig` creates the PASS client.
* **Harvest** (package `harvest`):
  * `NihmsHarvester` logs in, divides the months to harvest into batches, and downloads the CSV of each batch to the data directory.
  * `NihmsLoginService` logs in to NIHMS with the eRA Commons account.
  * `NihmsHttpClient` holds the HTTP client and the session cookies shared by the login and the download. The cookies are kept in memory only.
* **Transform and load** (package `load`):
  * `NihmsTransformLoadService` reads the CSV with `NihmsCsvProcessor` and processes each record.
  * `NihmsCsvProcessor` validates the columns and converts each manuscript and grant combination to a `NihmsPublication` (package `model`), whose `NihmsStatus` is derived from the `current-status` column.
  * `NihmsPublicationToSubmission` transforms a `NihmsPublication` to a `SubmissionDTO`, which is composed of `Publication`, `RepositoryCopy`, `Submission` and `Deposit` objects and what needs to be updated.
  * `SubmissionLoader` loads the `SubmissionDTO` into PASS.
  * `CompletedPublicationsCache` records the completed manuscripts that do not need to be processed again.
* **Services used by the transform and load**:
  * `NihmsPassClientService` (package `client`) provides the interactions with PASS via the PASS client.
  * `PmidLookup` (package `entrez`) retrieves the record of a PMID from the [NCBI Entrez API](https://www.ncbi.nlm.nih.gov/books/NBK25497/).

#### How the login works

NIHMS does not have its own sign-in form. The eRA Commons route listed on the NIHMS login page goes to the NCBI sign-in, which hands the browser to the NIH Login page through redirects and forms that a browser submits with JavaScript. After the user name and password are posted, the same kind of hand-off leads back to NIHMS with a session.

`NihmsLoginService` follows that chain the way a browser does: redirects are followed, and each page that holds a form is answered by submitting the form. The only form that is filled in is the one with a password field. The login has completed when the chain is back on the NIHMS host.

This has two consequences:

* The account must sign in with a **user name and password only**. If NIH asks for a second factor, the login stops with an error that names the page it could not answer.
* The login depends on the sign-in pages of NIH. If NIH changes them in a way the NIHMS Loader cannot follow, the run fails with a `NihmsLoginException` that names the host, path and title of the page. Until the NIHMS Loader is updated, the CSV can be downloaded from the institutional monitor in a browser and loaded with the `-f` option.

## Next Step / Institution Configuration

Configuring the NIHMS Loader to run at an institution requires an [eRA Commons](https://www.era.nih.gov/) account that has access to the NIHMS institutional monitor of the institution. Institutions that are universities typically have an Office of Research, and that is a good starting point for finding out how eRA Commons accounts and roles are assigned; typically a Signing Officer at the Office of Research can perform this function. See [NIHMS Credentials Configuration](../../infrastructure-documenation/operations-production/ops-nihms.md#nihms-data-loader) for details.

To check the account, log in to [NIHMS](https://www.nihms.nih.gov/login/) with the eRA Commons option and open the [institutional monitor](https://www.nihms.nih.gov/institution/). The list of manuscripts shown there, and its CSV download, is the data that the NIHMS Loader uses.

Once the account has been established, configuring the infrastructure where the NIHMS Loader runs is the next step. Since it is a Java application it can be scheduled as a cron job on a server or run in the cloud. At Johns Hopkins University it is run by using [AWS Batch and ECS](../../welcome-guide/deployment-architecture.md#pass-deployment-architecture), with the credentials in the AWS Systems Manager Parameter Store. More information can be found in the [Operation/Production Data Loaders section](../../infrastructure-documenation/operations-production/ops-loaders.md#nihms-data-loader).

## Related Information

The resources below will assist in setting up the accounts required to run the NIHMS Loader and understanding the submission process.

* NIHMS Resources
  * [NIH Manuscript Submission](https://www.nihms.nih.gov)
  * [NIH Manuscript Submission Process](https://www.nihms.nih.gov/about/overview/)
  * [NIHMS institutional monitor](https://www.nihms.nih.gov/institution/)
* PubMed Central Resources
  * [PMC APIs](https://www.ncbi.nlm.nih.gov/pmc/tools/developers/#pmc-apis)
* eRA Resources
  * [eRA Commons](https://www.era.nih.gov/)
