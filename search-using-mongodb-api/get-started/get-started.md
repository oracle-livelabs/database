# Get Started with Your LiveLabs Sandbox

## Introduction

In this lab, sign in to the OCI Console with your LiveLabs Sandbox credentials. Open your assigned compartment and launch Cloud Shell from its details page first. This gives Cloud Shell time to provision before you need it. Then locate the provisioned Autonomous AI Database, open its SQL worksheet, install MongoDB Shell, and verify the MongoDB API connection.

Estimated Time: 20 minutes

### Objectives

In this lab, you will:

- Access the OCI Console with the credentials supplied by LiveLabs
- Open the assigned sandbox compartment and initialize Cloud Shell
- Locate the provisioned Autonomous AI Database and open its SQL worksheet
- Retrieve the MongoDB API connection string
- Install MongoDB Shell in OCI Cloud Shell
- Connect to the database and verify the MongoDB API endpoint

### Prerequisites

- An active LiveLabs Sandbox reservation
- The OCI and database credentials shown under **View Login Info**
- A supported web browser

> **Note:** LiveLabs provisions your Autonomous AI Database with the MongoDB API enabled and network access configured. You do not need to enable the API or change access rules. Access control lists (ACLs) define which clients or networks may connect. For background on this setup, see [Oracle's MongoDB API setup guide](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/mongo-using-oracle-database-api-mongodb.html).

## Task 1: Access the OCI Console

1. Return to your LiveLabs reservation and select **View Login Info**.

2. Review the **Tenancy Information** and **Environment Details** sections.

    ![LiveLabs View Login Info with tenancy and database field labels visible and example values blurred](./images/view-login-info.png)

    - **Tenancy Name** and **Region** identify the OCI account and region. Use them with the OCI username and password supplied for your reservation to sign in.
    - **Compartment** and **Compartment OCID** identify the sandbox compartment you select in Task 2.
    - **Target ATP Name** identifies the Autonomous AI Database provisioned for you.
    - **Target ATP Admin Password** is the database `ADMIN` password for SQL and MongoDB API connections. It is different from your OCI password.

3. Select **Launch OCI**. If that option is not available, open [cloud.oracle.com](https://cloud.oracle.com) in a new browser tab.

4. Enter the cloud account or tenancy name from **View Login Info**.

5. Use OCI direct sign-in with the supplied username and password.

6. Confirm that the region displayed in the OCI Console matches the region assigned to your sandbox.

## Task 2: Open your sandbox compartment and start Cloud Shell

1. Open the OCI navigation menu, select **Governance & Administration**, and then select **Tenancy Explorer**.

    ![OCI navigation menu with Governance & Administration selected and Tenancy Explorer highlighted under Tenancy Management](./images/open-tenancy-explorer.png)

2. In the compartment picker, select the compartment assigned to your LiveLabs Sandbox.

3. Select the compartment name to open its details page. Confirm that the OCI Console region matches the region assigned to your sandbox.

    The page may display a `Resource Not Found` or authorization error. You can ignore this message. Open the compartment details, then launch Cloud Shell in the next step.

4. In the OCI Console header, select the **Cloud Shell** icon, then select **Cloud Shell**. Wait until the terminal prompt appears before continuing.

    ![OCI Console with the Cloud Shell terminal open at the bottom of the page](./images/open-cloud-shell.png)

    The compartment page address follows this pattern after Cloud Shell opens:

    ```text
    https://cloud.oracle.com/identity/compartments/<compartment-ocid>?region=<region-identifier>&cloudshell=true
    ```

5. Keep the Cloud Shell panel open while you continue to Task 3. Starting it now gives the environment time to provision before you use it later in this lab.

## Task 3: Locate the database and open SQL

1. Open the OCI navigation menu, select **Oracle AI Database**, and then select **Autonomous AI Database**.

    ![OCI navigation menu with Oracle AI Database and Autonomous AI Database highlighted](./images/navigate-to-autonomous-ai-database.png)

2. Select the compartment supplied for your LiveLabs Sandbox.

3. Open the provisioned Autonomous AI Database and confirm that its lifecycle state is **Available**.

4. Select **Database Actions**, and then open **SQL**.

    ![Autonomous AI Database details page with the Database Actions menu open and SQL selected](./images/open-database-actions.png)

5. Keep the SQL worksheet open in a browser tab. You use it in Lab 1.

## Task 4: Prepare the embedding model in Object Storage

1. Download the multilingual E5-base archive provided for this workshop to your local computer:

    [Download multilingual E5-base ONNX model](https://c4u04.objectstorage.us-ashburn-1.oci.customer-oci.com/p/947D91JvPa6rhbK2wU8CcNkuaj3J4Mt6AWHCaRj9vRfDCuwSMDtLAVuLURpNPG2N/n/c4u04/b/livelabsfiles/o/labfiles/multilingual_e5_base_augmented.zip)

2. Extract the ZIP archive on your local computer and locate `multilingual_e5_base.onnx`.

    The embedding model shapes semantic-search results. Models represent meaning differently. More dimensions can capture finer distinctions and may improve results. This workshop uses the 768-dimension multilingual E5-base model. If you choose another model, use its dimension count for the checks and vector index.

    If you want to learn more, see [AI Vector Search Overview](https://docs.oracle.com/en/database/oracle/oracle-database/26/vecse/overview-ai-vector-search.html).

3. Open the OCI navigation menu. Select **Storage**, then **Buckets**.

    ![OCI navigation menu with Storage and Buckets highlighted](./images/open-object-storage-buckets.png)

4. Before you create your bucket, check that you are working in your own sandbox. On the **Buckets** page, look under **Applied filters** and check the **Compartment** value. Compare it with the **Compartment** listed in your LiveLabs **View Login Info**.

    If they match, you are ready to continue. If a different compartment is selected, use the **Compartment** filter to select the one supplied for your sandbox. The screenshot highlights where to look; your compartment name will be different.

    ![OCI Buckets page with the Compartment filter highlighted and the numeric portion of the example compartment name blurred](./images/verify-sandbox-compartment.png)

    An empty bucket list is normal here. You will create your bucket in the next step.

5. Create a bucket to hold your embedding model. On the **Buckets** page, select **Create bucket**. In the **Bucket name** field, enter a unique name for your bucket.

    Leave the remaining settings at their defaults. You do not need to change the storage tier or enable any additional options for this lab.

    ![OCI Create bucket page with the Bucket name field filled in, default settings unchanged, and an arrow pointing to the Create bucket button](./images/create-model-bucket.png)

    Select **Create bucket** at the bottom of the page. When creation finishes, continue to the next step to upload your model.

6. In the **Buckets** list, select the name of the bucket you just created. Open **Objects**, then select **Upload objects** (or **Upload**, depending on your Console layout).

    In the upload panel, look for the area where you can drop a file or select one from your computer. Drag the extracted `multilingual_e5_base.onnx` file into this area, or use the file-selection link to browse to it. Select the `.onnx` file, not the ZIP archive you downloaded. If you only see the ZIP archive, extract it on your computer first. Then return here to select the model file.

    Leave the optional **Object name prefix** field blank so the object keeps the name `multilingual_e5_base.onnx`. You do not need to enter a namespace or add response headers or metadata for this lab. If the panel offers a **Storage tier** setting, use **Standard** and leave the other upload settings at their defaults.

    After selecting or dropping the file, check that `multilingual_e5_base.onnx` appears under **File upload**. Select **Next** to continue to **Review and upload files**. Review the file list before starting the upload.

    ![OCI Review and upload files page showing the E5-base ONNX model and the highlighted Upload objects button](./images/review-model-upload.png)

    Select **Upload objects** to start the upload. Watch the progress bar and wait until the upload completes, then select **Close**.

7. Open **Objects** inside your bucket and look for `multilingual_e5_base.onnx`.

    ![OCI bucket details with the Objects tab selected, the E5-base ONNX model listed, its options menu at the right, and the Last modified date blurred](./images/find-model-object.png)

    Open the file's options menu (three dots), then select **Create pre-authenticated request**.

    A pre-authenticated request (PAR) gives Autonomous AI Database a time-limited link to download your model. You do not need to make the bucket public.

    In the **Create pre-authenticated request** form, set the following:

    - **Name**: Enter a unique name for your request.
    - **Pre-authenticated request target**: Select **Object** to limit the link to this model file.
    - **Object name**: Confirm that it matches the model file you uploaded, `multilingual_e5_base.onnx`.
    - **Access type**: Select **Permit object reads**. The database only needs to download the model, so do not enable writes.
    - **Expiration**: Choose a date and time after you plan to finish the workshop. The Console displays expiration times in UTC.

    ![OCI Create pre-authenticated request form with a request name, Object selected as the target, the E5-base ONNX object name, and the Create pre-authenticated request button highlighted](./images/create-model-par.png)

    Select **Create pre-authenticated request**. In the confirmation window, copy the complete **Pre-authenticated request URL** before selecting **Close**. OCI shows this URL only once. If you close the window without copying it, create a new request.

    Keep the URL private. Anyone with the link can read the model until the request expires. Do not include it in shared screenshots or public repositories.

8. Keep the PAR URL available. In Lab 1, replace `<multilingual-e5-base-onnx-model-url>` with this URL so Autonomous AI Database can load the model.

## Task 5: Retrieve the MongoDB API connection string

1. Return to the Autonomous AI Database details page.

2. Select the **Tool configuration** tab.

3. Locate **MongoDB API**, and then select **Copy** under **Access URL**.

    ![Tool configuration page with the MongoDB API access URL and Copy button highlighted](./images/copy-mongodb-api-url.png)

4. Paste the connection string into a temporary text editor. It has the following shape:

    ```text
    mongodb://[user:password@]<adb-host>:27017/[user]?authMechanism=PLAIN&authSource=$external&ssl=true&retryWrites=false&loadBalanced=true
    ```

5. Keep this temporary copy available for Task 7. Do not share or publish the completed connection string after you add the password.

## Task 6: Install MongoDB Shell in Cloud Shell

**NOTE**: MongoDB Shell is a tool provided by MongoDB Inc. Oracle is not associated with MongoDB Inc, and has no control over the software. These instructions are provided simply to help you learn about MongoDB Shell. Links may change without notice.

Check the official MongoDB download website for latest versions and instructions, e.g.:

<https://www.mongodb.com/try/download/shell>

1. Use the Cloud Shell session you opened in Task 2. If you closed it, return to the assigned compartment details page in Tenancy Explorer and launch Cloud Shell there.

2. Create a directory for MongoDB Shell and change to that directory.

    ```bash
    <copy>
    mkdir -p $HOME/mongosh
    cd $HOME/mongosh
    </copy>
    ```

3. Check the Cloud Shell processor architecture.

    ```bash
    <copy>
    uname -m
    </copy>
    ```

    Use `x86_64` for an Intel or AMD Cloud Shell. Use `aarch64` for an ARM Cloud Shell.

4. Download the MongoDB Shell 2.9.2 archive that matches your Cloud Shell architecture.

    For `x86_64`:

    ```bash
    <copy>
    curl -L https://downloads.mongodb.com/compass/mongosh-2.9.2-linux-x64.tgz -o mongosh.tgz
    </copy>
    ```

    For `aarch64`:

    ```bash
    <copy>
    curl -L https://downloads.mongodb.com/compass/mongosh-2.9.2-linux-arm64.tgz -o mongosh.tgz
    </copy>
    ```

5. Extract the archive.

    ```bash
    <copy>
    tar -xzf mongosh.tgz --strip-components=1
    </copy>
    ```

6. Add MongoDB Shell to `PATH` for the current Cloud Shell session.

    ```bash
    <copy>
    export PATH="$HOME/mongosh/bin:$PATH"
    </copy>
    ```

7. Verify the installation.

    ```bash
    <copy>
    mongosh --version
    </copy>
    ```

8. Confirm that the command returns version `2.9.2`. An `Exec format error` means you downloaded the wrong architecture. Download and extract the other archive, then retry. If you close Cloud Shell, run the `export PATH` command again after reopening it.

## Task 7: Complete the connection string and connect

1. In your temporary text editor, replace `[user:password@]` with `ADMIN:<encoded-password>@`.

2. Replace `[user]` after port `27017` with `admin`.

3. Percent-encode any reserved characters in the database password before placing it in the URI. Use these common replacements:

    - Replace `#` with `%23`.
    - Replace `$` with `%24`.
    - Replace `%` with `%25`.
    - Replace `&` with `%26`.
    - Replace `/` with `%2F`.
    - Replace `:` with `%3A`.
    - Replace `?` with `%3F`.
    - Replace `@` with `%40`.

4. Review this fictional example. It uses database password `Welcome#123`, encoded as `Welcome%23123`:

    ```text
    mongodb://ADMIN:Welcome%23123@moviesdb.adb.us-ashburn-1.oraclecloudapps.com:27017/admin?authMechanism=PLAIN&authSource=$external&ssl=true&retryWrites=false&loadBalanced=true
    ```

5. In Cloud Shell, run `mongosh` followed by your completed connection string in single quotation marks.

    ```bash
    <copy>
    mongosh 'mongodb://ADMIN:<encoded-password>@<adb-host>:27017/admin?authMechanism=PLAIN&authSource=$external&ssl=true&retryWrites=false&loadBalanced=true'
    </copy>
    ```

    Replace `<encoded-password>` and `<adb-host>` with the values from your sandbox. Keep the entire command on one line. Single quotation marks prevent Cloud Shell from interpreting `$external` as a shell variable.

6. Wait for the MongoDB Shell prompt. Do not save, share, or capture a screenshot of the completed connection string.

## Task 8: Verify the connection

1. At the MongoDB Shell prompt, send a ping command.

    ```javascript
    <copy>
    db.runCommand({ ping: 1 })
    </copy>
    ```

2. Confirm that the result contains:

    ```javascript
    { ok: 1 }
    ```

3. Display the current database name and the available collections.

    ```javascript
    <copy>
    db.getName()
    show collections
    </copy>
    ```

4. Confirm that the current database is `admin`. The collection list can be empty because Lab 1 loads the `MOVIES` collection.

5. Keep Cloud Shell and the SQL worksheet open. You use both in Lab 1.

You are ready to proceed to Lab 1, where you load and verify the movie search environment.

## Learn More

- [Using Oracle AI Database API for MongoDB](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/mongo-using-oracle-database-api-mongodb.html)
- [MongoDB Shell Download](https://www.mongodb.com/try/download/shell)
- [OCI Cloud Shell](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/cloudshellintro.htm)
- [AI Vector Search Overview](https://docs.oracle.com/en/database/oracle/oracle-database/26/vecse/overview-ai-vector-search.html)

## Acknowledgements

- **Author** - Gael Palomino
- **Last Updated By/Date** - Gael Palomino, December 2026
