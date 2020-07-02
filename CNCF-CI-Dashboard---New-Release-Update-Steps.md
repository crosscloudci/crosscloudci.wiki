# Steps for updating the Graduating and Incubating CNCF Project Versions across cncf.ci Environments
### Getting Started

1. Verify the new or latest stable version on the project github release page. If there's a new stable release, proceed to step 2. 
    * If the latest stable release has no updates, move to next project in the list to check for updates.
2. Login to [gitlab.dev.cncf.ci](https://gitlab.dev.cncf.ci) (Gitlab Web UI)
    * Locate the project that has a new release in the list of projects. **Projects** > **Explore Projects** > **All** > **Filter By Name** (to search or narrow the list):
    * Browse to **CI/CD** > **Pipelines** under the project settings (left sidebar menu).
    * Click **Run Pipeline** in the upper right side and select the latest stable version you intend to test and click Create Pipeline once found and selected in the "Create for" dropdown field.
3. You should be on the pipeline status jobs page after creating the pipeline. You can watch the individual jobs by clicking on each job which indicates if the jobs are queue, pending, running, failed :x: or passed :heavy_check_mark:
4. If any of the pipeline jobs fail, document the issue by opening a bug or issue with the details. Link to the failed job, snippet of the job log if possible, etc.
5. If all jobs pass from the pipeline, create a PR (pull request) under the [github.com/crosscloudci](https://github.com/crosscloudci) project repo by editing the `cncfci.yml` file with the stable version release you tested which should be referenced as:
    `stable_ref: "v0.0.0"`
6. Assign the PR for review and merge.
7. Once the PR and updates have been merged into the `master` branch, you may proceed.

### Skip CIDEV Testing

1. Skip running trigger client for master branch which would update [cidev.cncf.ci](https://cidev.cncf.ci)
1. Create PR from `master` to `integration` branch.
2. Assign the PR for review and for another team member to merge. Once merged into `integration` you can proceed to test in dev.

### Test on DEV

1. If the stable release update is now reflected in `integration`, proceed to run the trigger client for dev.cncf.ci (which uses integration branch for project builds).
    *  You can follow the trigger client quick howto [here](https://github.com/vulk/cncf_ci/wiki/OpsHowto#running-trigger-client).
3. Check https://dev.cncf.ci and gitlab.dev.cncf.ci for the job status of the project that was updated.
4. After the job has run; if it reports a failure, document the issue and open a issue for further diagnosis.
5. If the job passes all pipeline steps, create PR to update cncfci.yml from `integration` to `staging` branch.
6. Assign the PR and wait for the PR to be merged before proceeding. Once merged into `staging` you can proceed to staging.

### Test on Staging

1. If the stable release update is now reflected in the `staging` branch, proceed to the next step.
2. Run trigger client for staging.cncf.ci (which uses staging branch). 
    *  You can follow the trigger client quick howto [here](https://github.com/vulk/cncf_ci/wiki/OpsHowto#running-trigger-client).
3. Check https://staging.cncf.ci and gitlab.staging.cncf.ci for the job status of the project that was updated.
4. After the job has run; if it reports a failure, document the issue and open a issue for further diagnosis.
5. If the job passes all pipeline steps, create PR to update cncfci.yml from`staging` to `production` branch.
6. Assign the PR and wait for the PR to be merged before proceeding. Once merged into `production` you can proceed to testing or verifying job completion on production.

### Test on Production

Production is different from the lower environments as it runs nightly via scheduled cron.

If you can wait until the next day to verify if the job passes production, just wait to verify the job status on [cncf.ci](https://cncf.ci) after 24 hours.

If you need to test the project immediately, proceed with the following steps:
1. Run trigger client for production (cncf.ci) (which uses production branch).
1. Check https://cncf.ci and gitlab.cncf.ci for job status and results.
1. If the build fails, document issue in a new bug.
2. If the build passes, you're at the end of the line.
