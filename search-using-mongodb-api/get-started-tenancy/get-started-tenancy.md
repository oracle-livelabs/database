# Get Started in Your OCI Tenancy

## Introduction

In this lab, create an Autonomous AI JSON Database (AJD) in your Oracle Cloud Infrastructure (OCI) tenancy. You can also reuse an existing AJD or Autonomous AI Transaction Processing (ATP) database. Configure network access, verify the MongoDB API, and open a SQL worksheet. Then install MongoDB Shell (`mongosh`) in Cloud Shell or on your own computer and verify the connection.

Estimated Time: 30 minutes, plus database provisioning and model transfer time

### Objectives

In this lab, you will:

- Sign in to your OCI tenancy
- Create an AJD or reuse an existing AJD or ATP database running Oracle AI Database 26ai
- Allow your connection sources through the database access control list (ACL)
- Verify the MongoDB API, enable it if needed, and open a SQL worksheet
- Enable the MongoDB preview as an Autonomous AI Database administrator
- Allow the preview setting to propagate and reset MongoDB Shell connections
- Retrieve the MongoDB API connection string
- Install MongoDB Shell in OCI Cloud Shell or on your own computer
- Connect to the database and verify the MongoDB API endpoint

### Prerequisites

- An OCI free or paid tenancy with access to Autonomous AI Database and Object Storage. You need permission to create or manage resources in your chosen compartment.
- Access to Cloud Shell, or a computer where you can install MongoDB Shell
- The `ADMIN` password if you reuse an existing database; otherwise, you set it during creation
- A supported web browser

You do not need to provision a separate MongoDB server. Oracle AI Database API for MongoDB lets MongoDB-compatible tools work with JSON collections stored in Autonomous AI Database. The tasks below prepare both the database and the client connection.

> **Note:** Labs 1–3 create a `MOVIES` collection, load an ONNX model, and add search indexes. Do not use a production schema or a schema that already contains objects named `MOVIES` or `MULTILINGUAL_E5_BASE`.

## Task 1: Sign in to your OCI tenancy

1. Open [cloud.oracle.com](https://cloud.oracle.com).

2. Enter your cloud account name or tenancy name, then select **Next**.

3. Sign in with an OCI user that can create or manage resources in the compartment you will use. If your tenancy uses single sign-on, select the identity provider shown on the sign-in page and complete that sign-in flow.

4. Select the OCI Console region where you will create or reuse the database. Use your tenancy's home region if you plan to create an Always Free database.

## Task 2: Create an AJD or reuse an existing database

1. Open the OCI navigation menu, select **Oracle AI Database**, and then select **Autonomous AI Database**.

    ![OCI navigation menu with Oracle AI Database and Autonomous AI Database highlighted](./images/navigate-to-autonomous-ai-database.png)

2. Select the compartment where you can create resources or where your existing workshop database resides.

3. If you already have a dedicated, nonproduction **AJD** or **ATP** database running **Oracle AI Database 26ai**, you can reuse it. Open the database and confirm that its lifecycle state is **Available**, then continue to **Task 3**. Check network access and the MongoDB API configuration. You do not need to change an existing ATP database to AJD.

4. Otherwise, select **Create Autonomous AI Database**. Confirm the **Compartment**, enter a **Display name**, and enter a unique **Database name** containing letters and numbers.

    ![Database creation form with AJD entered in the Display name and Database name fields](./images/create-ajd-basic-information.jpg)

5. Select **JSON** as the workload and **26ai** as the database version. Size compute and storage according to your workload's needs. This lab requires minimal compute and storage, so an **Always Free** instance is sufficient and recommended. Select **Always Free** when available in your tenancy's home region.

    ![Workload type cards with JSON selected instead of Lakehouse, Transaction Processing, or APEX](./images/select-json-workload.jpg)

    ![Database configuration section with Always Free selected, Developer disabled, and database version 26ai](./images/select-database-version.jpg)

6. Under **Administrator credentials creation**, set and confirm the password for `ADMIN`. Save it securely. This is the database password, not your OCI Console password.

    ![Administrator credentials creation section showing the ADMIN username and empty Password and Confirm password fields](./images/set-admin-credentials.jpg)

7. For this new, disposable workshop database, under **Network access**, select **Secure access from allowed IPs and VCNs only**. Set **IP notation type** to **CIDR block** and enter `0.0.0.0/0` in **Values**. This includes both your browser and the client running `mongosh`, without adding individual IP addresses.

    **Note:** The MongoDB API cannot be enabled without network access controls. Configure an ACL as shown above, or use a private endpoint.

    **Workshop-only setting:** `0.0.0.0/0` allows connections from every IPv4 address. Database authentication and TLS are still required. Use this setting only for a disposable instance with no sensitive data, not a production or shared database. Remove the broad rule or delete the dedicated instance when you finish. For restricted access or an existing database, follow **Task 4** instead.

    ![Network access section with allowed IPs and VCNs selected, CIDR block as the notation type, and 0.0.0.0/0 entered in Values](./images/configure-ajd-network-access.jpg)

8. Review the remaining settings, then select **Create Autonomous AI Database**. Wait for the lifecycle state to change from **Provisioning** to **Available**. Keep the database details page open.

    For the complete creation flow and current configuration options, see [Provision an Autonomous AI Database Instance](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/autonomous-provision.html).

## Task 3: Set up Cloud Shell or use your own computer

You can run `mongosh` in OCI Cloud Shell or on your own laptop or desktop. Choose the terminal you want to use for the workshop.

1. To use your own computer, open a local terminal. Use the [install MongoDB Shell](https://www.mongodb.com/docs/mongodb-shell/install/) guide for your operating system in **Task 9**. You do not need to open Cloud Shell. Continue to **Task 4** to review network access.

2. To use Cloud Shell, select the **Cloud Shell/Code Editor** icon in the OCI Console header, then select **Cloud Shell**. Wait for the terminal prompt; your first session may take a few minutes to provision.

    ![OCI Console header with the Cloud Shell menu option highlighted](./images/open-cloud-shell.png)

    Keep the terminal open for the MongoDB Shell installation in **Task 9**.

## Task 4: Review network access

An access control list (ACL) defines which connection sources can reach the database. The MongoDB API requires an ACL-configured public endpoint or a private endpoint.

1. If you used `0.0.0.0/0` when creating the disposable workshop database in **Task 2**, network setup is complete. You do not need to find your public IP or add separate rules for Cloud Shell and your browser. Continue to **Task 5**.

2. Do you prefer restricted access, or are you reusing an existing AJD or ATP database? Follow [Configure Network Access with Access Control Rules (ACLs)](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/access-control-rules-autonomous.html). Allow the public IP address or CIDR range of the client running `mongosh`. Also allow the browser you use for **Database Actions**. Do not replace an existing database's rules with `0.0.0.0/0` just for this workshop.

    With Cloud Shell, allow the [Cloud Shell session's public IP](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/devcloudshellgettingstarted.htm), not just your laptop's IP. If the session's public IP changes, update the corresponding rule before reconnecting.

3. If your existing database uses a private endpoint, keep its network design. Use a client that can reach that network, such as [Cloud Shell Private Networking](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/cloudshellintro_topic-Cloud_Shell_Networking.htm). See [Configure Network Access with Private Endpoints](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/private-endpoints-autonomous.html) for that setup.

Continue to **Task 5** once your selected client can reach the database.

## Task 5: Verify the MongoDB API and open SQL

AJD enables the MongoDB API by default. ATP normally starts with the API disabled. Check its current status before making changes; an existing database may already have the required configuration.

1. On the database details page, open **Tool configuration** and confirm that **Database Actions** is **Enabled**.

    ![Database details with the Tool configuration tab and enabled Database actions section outlined in red; the database name and both access URLs are blurred](./images/verify-database-actions-enabled.jpg)

    Locate **MongoDB API** and check for **Enabled** and an access URL.

    ![MongoDB API section showing Status Enabled and an Edit button, with the connection URL blurred](./images/verify-mongodb-api-enabled.jpg)

    Also confirm that **Web Access (ORDS)** is **Enabled**.

    ![Web Access (ORDS) section showing Status Enabled, with the database access URL blurred](./images/verify-ords-enabled.jpg)

    If all three tools are enabled, continue to **step 4** without editing them.

2. If a required tool is disabled, select **Edit** beside it. Your Console layout may show **Edit tool configuration** instead. Turn on only the disabled tools. For MongoDB API, turn on **Enable MongoDB API**. If **Web Access (ORDS)** is disabled, enable it and apply that change first. Then enable the dependent tools.

    ![Configure tools panel with Enable MongoDB API switched on and the Cancel and Apply buttons visible](./images/configure-mongodb-api.jpg)

3. Select **Apply** if you made changes. Wait for **Available**, then confirm that **MongoDB API** shows an access URL. The API still requires the network access from **Task 4**, even when AJD enables it by default.

    Always Free databases do not offer tool enable/disable controls. If an access URL is missing and no edit control is available, review the setup guide below before continuing.

    See [Manage Autonomous AI Database Built-in Tools](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/autonomous-tools.html) and [Configure Access for MongoDB and Enable MongoDB](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/mongo-using-oracle-database-api-mongodb.html#GUID-49018B09-9712-44DC-A950-B8129E7DA0D2) for reference.

4. Select **Database Actions**, then **SQL**. Sign in with the database username `ADMIN` and its password, not your OCI Console credentials.

    ![Database details page with the Database actions menu open and SQL listed, with the database display name blurred](./images/open-database-actions-sql.jpg)

    For convenience, this workshop uses `ADMIN` for both SQL and `mongosh` on a dedicated, nonproduction database. Do not use an administrator account as your application's production login.

    If you prefer a dedicated database user, follow [Create a Test Autonomous AI Database User for MongoDB](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/mongo-using-oracle-database-api-mongodb.html#GUID-C161A1F8-12CD-4F74-9F7C-423ABF892D8C). The user needs **Web Access** (an ORDS-enabled schema), the `SODA_APP` role, `CREATE SESSION`, `CREATE TABLE`, and quota on tablespace `DATA`. These are the MongoDB API requirements, not all the privileges needed for this workshop. Ask your administrator to grant the permissions for loading collection data and ONNX models, including `CREATE MINING MODEL` for [model import](https://docs.oracle.com/en/database/oracle/oracle-database/26/vecse/import-onnx-models-oracle-ai-database-end-end-example.html). Use that same user in SQL and `mongosh`. The collection and model must be in the same schema. The preview property in **Task 7** must still be set by an administrator.

5. Keep the SQL worksheet open in a browser tab. You use it to enable the preview and to run Lab 1.

## Task 6: Prepare the embedding model in Object Storage

1. Download the multilingual E5-base archive provided for this workshop to your local computer:

    [Download multilingual E5-base ONNX model](https://c4u04.objectstorage.us-ashburn-1.oci.customer-oci.com/p/947D91JvPa6rhbK2wU8CcNkuaj3J4Mt6AWHCaRj9vRfDCuwSMDtLAVuLURpNPG2N/n/c4u04/b/livelabsfiles/o/labfiles/multilingual_e5_base_augmented.zip)

2. Extract the ZIP archive on your local computer and locate `multilingual_e5_base.onnx`.

    The embedding model shapes semantic-search results. Models represent meaning differently. More dimensions can capture finer distinctions and may improve results. This workshop uses the 768-dimension multilingual E5-base model. If you choose another model, use its dimension count for the checks and vector index.

    If you want to learn more, see [AI Vector Search Overview](https://docs.oracle.com/en/database/oracle/oracle-database/26/vecse/overview-ai-vector-search.html).

3. Open the OCI navigation menu. Select **Storage**, then **Buckets**.

    ![OCI navigation menu with Storage and Buckets highlighted](./images/open-object-storage-buckets.png)

4. Choose a bucket for your embedding model. If you already have a suitable bucket in your tenancy, use it and continue to the next step.

    To create a new bucket, select **Create bucket** on the **Buckets** page. In the **Bucket name** field, enter a unique name for your bucket. Leave the remaining settings at their defaults. You do not need additional options for this lab.

    ![OCI Create bucket page with the Bucket name field filled in, default settings unchanged, and an arrow pointing to the Create bucket button](./images/create-model-bucket.png)

    Select **Create bucket** at the bottom of the page. When creation finishes, continue to the next step to upload your model.

5. In the **Buckets** list, select the name of the bucket you chose or created. Open **Objects**, then select **Upload objects** (or **Upload**, depending on your Console layout).

    In the upload panel, look for the area where you can drop a file or select one from your computer. Drag the extracted `multilingual_e5_base.onnx` file into this area, or use the file-selection link to browse to it. Select the `.onnx` file, not the ZIP archive you downloaded. If you only see the ZIP archive, extract it on your computer first. Then return here to select the model file.

    Leave the optional **Object name prefix** field blank so the object keeps the name `multilingual_e5_base.onnx`. You do not need to enter a namespace or add response headers or metadata for this lab. If the panel offers a **Storage tier** setting, use **Standard** and leave the other upload settings at their defaults.

    After selecting or dropping the file, check that `multilingual_e5_base.onnx` appears under **File upload**. Select **Next** to continue to **Review and upload files**. Review the file list before starting the upload.

    ![OCI Review and upload files page showing the E5-base ONNX model and the highlighted Upload objects button](./images/review-model-upload.png)

    Select **Upload objects** to start the upload. Watch the progress bar and wait until the upload completes, then select **Close**.

6. Open **Objects** inside your bucket and look for `multilingual_e5_base.onnx`.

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

7. Keep the PAR URL available. In Lab 1, replace `<multilingual-e5-base-onnx-model-url>` with this URL so Autonomous AI Database can load the model.

## Task 7: Enable the MongoDB preview

1. Confirm that you are signed in to Database Actions as the Autonomous AI Database `ADMIN` user.

2. Run the following block to enable the MongoDB preview:

    ```sql
    <copy>
    BEGIN
      ords_admin.set_property(
        p_key   => 'mongo.preview',
        p_value => 'true'
      );
      COMMIT;
    END;
    /
    </copy>
    ```

    Keep `true` lowercase and enclosed in single quotation marks.

3. Only an Autonomous AI Database administrator can run this block. The property name and value are case-sensitive: use `mongo.preview` and lowercase `'true'`. If you do not have administrator credentials, stop and ask an administrator to run it before you continue.

4. Disconnect any existing MongoDB API client sessions, including `mongosh`. New connections read the updated setting; existing connections do not.

5. You can connect immediately after setting the property. It may take up to 15 minutes for the setting to apply across the database.

6. If you chose a dedicated workshop user, wait for the administrator to enable the preview. Then return to a SQL worksheet signed in as that user. Keep SQL and `mongosh` on the same workshop schema for Labs 1–3.

## Task 8: Retrieve the MongoDB API connection string

1. Return to the Autonomous AI Database details page.

2. Select the **Tool configuration** tab.

3. Locate **MongoDB API**, and then select **Copy** under **Access URL**.

    ![Autonomous AI Database Tool configuration tab with MongoDB API access URL highlighted](./images/copy-mongodb-api-url.png)

4. Paste the connection string into a temporary text editor. It has the following shape:

    ```text
    mongodb://[user:password@]<adb-host>:27017/[user]?authMechanism=PLAIN&authSource=$external&ssl=true&retryWrites=false&loadBalanced=true
    ```

5. If the access URL is unavailable, return to **Task 5** and check that the tool is enabled. Do not use a SQL connection string or an Object Storage URL in its place.

6. Keep the temporary copy available for **Task 10**. Do not share or publish the completed connection string after you add the password.

## Task 9: Install MongoDB Shell

**NOTE**: MongoDB Shell is a tool provided by MongoDB Inc. Oracle is not associated with MongoDB Inc, and has no control over the software. These instructions are provided simply to help you learn about MongoDB Shell. Links may change without notice.

Check the official MongoDB download website for latest versions and instructions, e.g.:

[https://www.mongodb.com/try/download/shell](https://www.mongodb.com/try/download/shell)

1. Use the terminal you selected in **Task 3**. If you chose your own computer, follow the linked installation instructions on the download page above. Install MongoDB Shell for your operating system, then open a local terminal and run `mongosh --version`. Once it succeeds, continue to **Task 10**. The remaining steps in this task are for Cloud Shell only.

    If you chose Cloud Shell, return to the same open session. If you use a restricted ACL and started a new session, check its public IP. Update the relevant rule as described in **Task 4**. You do not need an IP update for the workshop's `0.0.0.0/0` rule.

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

4. Download the matching MongoDB Shell 2.9.2 archive.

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

8. Confirm that the command returns version `2.9.2`. An `Exec format error` means you downloaded the wrong architecture. Download and extract the other archive, then retry. If you close Cloud Shell, run the `export PATH` command after reopening it.

## Task 10: Complete the connection string and connect

1. In your temporary text editor, replace `[user:password@]` with `ADMIN:<encoded-password>@`. Use the database `ADMIN` password, not your OCI Console password.

2. Replace `[user]` after port `27017` with `admin`. If you created a dedicated user instead, use that user's credentials and schema name in the URI. Use the same schema as your SQL worksheet.

3. Percent-encode any reserved characters in the database password before placing it in the URI. Use these common replacements:

    - Replace `#` with `%23`.
    - Replace `$` with `%24`.
    - Replace `%` with `%25`.
    - Replace `&` with `%26`.
    - Replace `/` with `%2F`.
    - Replace `:` with `%3A`.
    - Replace `?` with `%3F`.
    - Replace `@` with `%40`.

    If your password contains other reserved characters, use the complete [URI percent-encoding reference](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/mongo-using-oracle-database-api-mongodb.html#GUID-44088366-81BF-4090-A5CF-09E56BB2ACAB).

4. Review this fictional example. It uses database user `ADMIN` and database password `Workshop#2026`, encoded as `Workshop%232026`:

    ```text
    mongodb://ADMIN:Workshop%232026@moviesdb.adb.us-ashburn-1.oraclecloudapps.com:27017/admin?authMechanism=PLAIN&authSource=$external&ssl=true&retryWrites=false&loadBalanced=true
    ```

5. In Cloud Shell or your local terminal, run `mongosh` followed by your completed connection string in single quotation marks. The command below works in Bash (including Cloud Shell), Zsh, and PowerShell.

    ```bash
    <copy>
    mongosh 'mongodb://ADMIN:<encoded-password>@<adb-host>:27017/admin?authMechanism=PLAIN&authSource=$external&ssl=true&retryWrites=false&loadBalanced=true'
    </copy>
    ```

    Replace `<encoded-password>` and `<adb-host>` with your values. Keep the entire command on one line. Single quotation marks prevent the shell from interpreting `$external` as a variable. On Windows, use PowerShell rather than Command Prompt for this quoting. Leave TLS enabled; do not add options that disable certificate validation.

6. Wait for the MongoDB Shell prompt. If you were already connected before the preview setting changed, exit that session and run this command again. Do not save, share, or capture a screenshot of the completed connection string.

## Task 11: Verify the connection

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

4. Confirm that the current database is `admin`, or the dedicated user's schema you placed in the URI. The collection list can be empty because Lab 1 loads the `MOVIES` collection.

5. If the connection fails, check the failing layer before changing the connection string:

    - **Timeout or connection reset**: Check the database endpoint and network access. With a restricted ACL, allow the public IP of the client running `mongosh`. Allowing your laptop's IP alone does not allow Cloud Shell.
    - **Authentication error**: Check the database username and password, percent-encoding, and `authSource=$external`. For a dedicated user, also check Web Access and the required grants.
    - **Database Actions cannot open**: Check that the browser's public IP is allowed, even if `mongosh` works from another source.

6. Keep your `mongosh` terminal and the SQL worksheet open. Use this same account for SQL and MongoDB API operations in Lab 1. If you chose your own computer, keep using your local `mongosh` session. Use it whenever a later lab says to return to Cloud Shell.

You are ready to proceed to Lab 1, where you load and verify the movie search environment.

## Learn More

- [Using Oracle AI Database API for MongoDB](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/mongo-using-oracle-database-api-mongodb.html)
- [About Autonomous JSON Database](https://docs.oracle.com/en/cloud/paas/autonomous-json-database/ajdug/autonomous-json-database.html)
- [Provision an Autonomous AI Database Instance](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/autonomous-provision.html)
- [Configure Network Access with Access Control Rules (ACLs)](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/access-control-rules-autonomous.html)
- [Create a Test Autonomous AI Database User for MongoDB](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/mongo-using-oracle-database-api-mongodb.html#GUID-C161A1F8-12CD-4F74-9F7C-423ABF892D8C)
- [MongoDB Shell Download](https://www.mongodb.com/try/download/shell)
- [OCI Cloud Shell](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/cloudshellintro.htm)
- [Cloud Shell Networking](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/cloudshellintro_topic-Cloud_Shell_Networking.htm)
- [AI Vector Search Overview](https://docs.oracle.com/en/database/oracle/oracle-database/26/vecse/overview-ai-vector-search.html)

## Acknowledgements

- **Author** - Gael Palomino
- **Last Updated By/Date** - Gael Palomino, December 2026
