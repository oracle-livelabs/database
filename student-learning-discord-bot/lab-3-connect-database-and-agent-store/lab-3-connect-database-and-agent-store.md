# Lab 3: Configure Database Storage and LiveLabs Search

## Introduction

Connect the bot to Autonomous Database. Set up its agent and memory tables, then load the bundled LiveLabs catalog for semantic search. The optional `*_USER` settings can point to separate accounts, but this lab uses one user for all three features. Task 1 uses `ADMIN` to install the schema objects and load examples; Task 3 configures the database credentials used by the bot.

Estimated Time: 35 minutes.

### Objectives

In this lab, you will:

- Configure one database user for the workshop features.
- Create the agent profile and personal-memory tables, then load and verify six example agent profiles.
- Validate wallet-backed node-oracledb connections without exposing secrets.
- Install the LiveLabs catalog, model, and vector embeddings.
- Verify database status, private storage, and semantic search.

### Prerequisites

- Finish Labs 1 and 2. Extract the current bot package on Compute.
- Autonomous Database is available, and its wallet is under `/home/opc/hackathon-bot/wallet`.
- Turn on Database Actions for the Autonomous Database.
--to-do: hablar si si necesitas hacer el paso 1 para apex, este paso contemplaba el onnx para natural language -> sql usando ia.

## Task 1: Create the Agent Profile Table and Load Examples

1. In OCI Database Actions, connect as `ADMIN`. Open **SQL Actions > SQL Worksheet**.

2. Download [setup-all-tables.sql](https://c4u02.objectstorage.us-ashburn-1.oci.customer-oci.com/p/9DEArLjsgbKXuJgQtSG95E8hMXRFtxgHR8jiHbqz4HgyVYXVnSo0SC_s-zq5CJA3/n/c4u02/b/hosted-files/o/setup-all-tables.sql). In the worksheet, open the downloaded file and select **Run Script**. 

    ![Create the AGENT_PROFILES table and unique name index](./images/lab-3-02-create-agent-profiles-table.png)

3. Download [seed-workshop-agents.sql](https://c4u02.objectstorage.us-ashburn-1.oci.customer-oci.com/p/9DEArLjsgbKXuJgQtSG95E8hMXRFtxgHR8jiHbqz4HgyVYXVnSo0SC_s-zq5CJA3/n/c4u02/b/hosted-files/o/seed-workshop-agents.sql). Open the downloaded file in the same SQL Worksheet and select **Run Script**. 
    ![Create the AGENT_PROFILES table and unique name index](./images/lab-3-02.5-create-agent-profiles-table.png)


## Task 3: Configure and Validate Database Access

1. On Compute, identify a low service name in the wallet.

    ```sh
    <copy>
    grep -E '^[A-Za-z0-9_-]+_low[[:space:]]*=' \
      /home/opc/hackathon-bot/wallet/tnsnames.ora
    </copy>
    ```

2. Edit `/home/opc/hackathon-bot/.env`. Enter the database and wallet credentials from these sources:

    - `ADB_USER`: the database schema user that owns the bot's agent and memory tables. The bot uses this same account for `/db`, agent profiles, and personal memory. If Task 1 installed the tables in `ADMIN`, use `ADMIN`; if you use a dedicated bot schema, install or grant the required tables to that schema first.
    - `ADB_PASSWORD`: the password for `ADB_USER`. Use the `ADMIN` password from Lab 1 only when `ADB_USER=ADMIN`; otherwise use the password set for the dedicated bot database user.
    - `ADB_CONNECT_STRING`: the low service alias found in `wallet/tnsnames.ora` in Task 3, Step 1. Copy the alias before the `=` sign, without quotes or an equals sign.
    - `ADB_WALLET_DIR`: the directory where Lab 2 extracted the wallet on Compute.
    - `ADB_WALLET_PASSWORD`: the password you chose when downloading the instance wallet in Lab 1. This is separate from the database user password.

    ```text
    <copy>
    ADB_USER=<BOT_DATABASE_USER>
    ADB_PASSWORD=<BOT_DATABASE_USER_PASSWORD>
    ADB_CONNECT_STRING=<TNS_ALIAS_FROM_WALLET>
    ADB_WALLET_DIR=/home/opc/hackathon-bot/wallet
    ADB_WALLET_PASSWORD=<WALLET_PASSWORD_FROM_LAB_1>
    </copy>
    ```

3. Protect `.env`, then run the deployment preflight. It checks required variables, private file permissions, wallet files and alias, a wallet-backed ADB connection, and the agent and memory tables. It does not print credential values or change database data.

    ```sh
    <copy>
    cd /home/opc/hackathon-bot
    chmod 600 .env
    npm run setup:check
    </copy>
    ```

## Task 4: Verify the Database-Backed Features

1. Start the bot temporarily and leave it running for these checks.

--to-do: mostrar que comandos ejecuta este paso
    ```sh
    <copy>
    npm start
    </copy>
    ```

2. In Discord, run `/db` and select **Check the bot connection to ADB**. Confirm the connection is available. Private agent, memory, and LiveLabs tables are intentionally excluded from generic `/db` discovery and queries.

3. The bot also provides `/agent` to create and manage personal agent profiles. The six `WORKSHOP_DEMO` examples used in this lab are loaded directly into the database in Task 2.

4. Keep the command-line LiveLabs result from Task 4 for comparison with the Discord result in Lab 4.

5. State a harmless preference in the channel, ask a generic follow-up, and use `/memory` to inspect the private channel-scoped note. Model-based automatic saving can skip ambiguous statements; use a clear first-person preference.

6. Leave `npm start` running. Lab 4 stops the foreground process before setting up systemd.

## Acknowledgements

- Authors: Cyrce Salinas Rojas and Ilan Gómez Guerrero
- Last Updated: Ilan Gómez Guerrero, November 2026
- Learn More: [Use an in-database transformer model](https://docs.oracle.com/en/database/oracle/oracle-database/26/selai/use-retrieval-augmented-generation-and-vectors.html)
