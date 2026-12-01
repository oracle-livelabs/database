# Lab 3: Configure Database Storage and LiveLabs Search

## Introduction

In this lab, you will set up the database objects used by the Discord bot and prepare LiveLabs semantic search. Use the `ADMIN` account for every database step in this lab. The bot's agent profile and personal-memory tables, along with the LiveLabs search tables and model, will all use the `ADMIN` schema.

Set `ADB_USER=ADMIN` and use the `ADMIN` password from Lab 1. The optional `LIVELABS_DB_USER` and `LIVELABS_DB_PASSWORD` settings are deprecated for this workshop; leave them blank. LiveLabs uses the `ADB_USER` and `ADB_PASSWORD` credentials and reuses the wallet and connection string from `ADB_*`.

This keeps the six sample agent profiles in `ADMIN.AGENT_PROFILES`, which Lab 5 uses for its APEX report. Do not create another database user for this workshop flow.

Estimated Time: 40 minutes.

### Objectives

In this lab, you will:

- Connect to Autonomous Database as `ADMIN`.
- Install and seed the bot's agent profile table in the `ADMIN` schema.
- Configure personal memory and LiveLabs semantic search using the same account.
- Check the bot's database connection from Discord.

### Prerequisites

- Finish Labs 1 and 2. The `hackathon-bot` package is extracted on Compute.
- Autonomous Database is available, and its wallet is under `/home/opc/hackathon-bot/wallet`.
- Database Actions is enabled for the Autonomous Database.
- The `ADMIN` password and wallet password from Lab 1 are available.

## Task 1: Install the Bot's Agent Profile Tables

1. In OCI Database Actions, sign in as `ADMIN` and open **SQL Actions > SQL Worksheet**.

2. Download [setup-all-tables.sql](https://c4u02.objectstorage.us-ashburn-1.oci.customer-oci.com/p/9DEArLjsgbKXuJgQtSG95E8hMXRFtxgHR8jiHbqz4HgyVYXVnSo0SC_s-zq5CJA3/n/c4u02/b/hosted-files/o/setup-all-tables.sql). Open the downloaded file in the SQL Worksheet connected as `ADMIN` and select **Run Script**.

    ![Run the SQL script to create the bot's agent profile table](./images/lab-3-02-create-agent-profiles-table.png)

3. Download [seed-workshop-agents.sql](https://c4u02.objectstorage.us-ashburn-1.oci.customer-oci.com/p/9DEArLjsgbKXuJgQtSG95E8hMXRFtxgHR8jiHbqz4HgyVYXVnSo0SC_s-zq5CJA3/n/c4u02/b/hosted-files/o/seed-workshop-agents.sql). Open it in the same worksheet and select **Run Script**. This loads six example profiles used later in the workshop.

    ![Load the six workshop example agent profiles](./images/lab-3-02.5-create-agent-profiles-table.png)

4. Confirm the table exists in the `ADMIN` schema.

    ```sql
    <copy>
    SELECT TABLE_NAME
    FROM USER_TABLES
    WHERE TABLE_NAME = 'AGENT_PROFILES';
    </copy>
    ```

    The result should include `AGENT_PROFILES`.

    ![SQL Worksheet confirming AGENT_PROFILES exists](./images/lab-3-03-confirm-agent-profiles-table.png)

## Task 2: Configure Database Credentials and Set Up Search

1. On Compute, find the low service alias in the wallet's `tnsnames.ora` file.

    ```sh
    <copy>
    grep -E '^[A-Za-z0-9_-]+_low[[:space:]]*=' \
      /home/opc/hackathon-bot/wallet/tnsnames.ora
    </copy>
    ```

    Use the alias before the `=` sign. The default shown in `.env.sample` is `discordadb_low`; use the alias that appears in your wallet.

2. Open the existing `.env` file. Keep the Discord and OpenRouter settings from Lab 2; update only the database settings. If you are editing from the terminal, use `nano`.

    ```sh
    <copy>
    cd /home/opc/hackathon-bot
    nano .env
    </copy>
    ```

    If you connected with VS Code Remote SSH, open `.env` in the Explorer and edit it directly in VS Code.


3. Set the database section of `.env` as shown. Use the wallet alias from Step 1. LiveLabs uses the same database credentials and wallet settings.

    ```text
    <copy>
    ADB_USER=ADMIN
    ADB_PASSWORD=<ADMIN_PASSWORD_FROM_LAB_1>
    ADB_CONNECT_STRING=<TNS_ALIAS_FROM_WALLET>
    ADB_WALLET_DIR=/home/opc/hackathon-bot/wallet
    ADB_WALLET_PASSWORD=<WALLET_PASSWORD_FROM_LAB_1>
    </copy>
    ```

    - `ADB_USER` is always `ADMIN` in this workshop.
    - `ADB_PASSWORD` is the `ADMIN` database password from Lab 1.
    - `ADB_CONNECT_STRING` is the TNS alias from the wallet, usually the low service.
    - `ADB_WALLET_DIR` is the directory where the wallet was extracted.
    - `ADB_WALLET_PASSWORD` is the wallet password, not the database password.

4. Save `.env`, restrict access to the file, create the personal-memory tables in the `ADMIN` schema, and check the setup.

    ```sh
    <copy>
    chmod 600 .env
    npm run memory:setup
    npm run memory:check
    </copy>
    ```

    The check should report that the memory tables and recent-notes index are installed.

    ![Memory table setup and check output](./images/lab-3-05-install-and-check-memory.png)

5. Install LiveLabs semantic search from the `hackathon-bot` directory.

    ```sh
    <copy>
    npm run livelabs:install
    </copy>
    ```

    This command installs the embedding model when needed, creates the LiveLabs tables, imports the bundled workshop catalog, generates vector embeddings, checks the imported data, and runs a sample semantic search. It uses `ADB_USER=ADMIN` and the shared wallet settings.

    ![LiveLabs semantic search installation and sample results](./images/lab-3-06-install-livelabs-search.png)

## Task 3: Check the Setup and Bot Connection

1. Run the setup check. It verifies `.env` permissions, wallet files, the TNS alias, the ADB connection, and the `AGENT_PROFILES` table in the `ADMIN` schema.

    ```sh
    <copy>
    npm run setup:check
    </copy>
    ```

    Confirm that each check reports `PASS` and the command ends with `Setup check passed.`

    ![Successful database and wallet setup check](./images/lab-3-08-setup-check-passed.png)

2. Start the bot and leave it running while you check its database connection.

    ```sh
    <copy>
    npm start
    </copy>
    ```

3. In Discord, run `/db` and set **action** to **Check the bot connection to ADB**. Submit the command to run the `status` check.

    ![Select the database connection status action in Discord](./images/lab-3-09-db-status-action.png)

    Confirm that the bot replies, “The bot connected to Oracle ADB successfully.”

    ![Discord confirms the bot connected to Oracle ADB](./images/lab-3-10-db-status-success.png)

4. Leave the bot running. Lab 4 stops the foreground process before installing the systemd service.

## Acknowledgements

- Authors: Cyrce Salinas Rojas and Ilan Gómez Guerrero
- Last Updated: Ilan Gómez Guerrero, December 2026
- Learn More: [Use an in-database transformer model](https://docs.oracle.com/en/database/oracle/oracle-database/26/selai/use-retrieval-augmented-generation-and-vectors.html)
