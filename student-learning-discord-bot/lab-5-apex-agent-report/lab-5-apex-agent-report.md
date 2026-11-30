# Lab 5: Build an APEX Report for Discord Agents

## Introduction

Create an Oracle APEX workspace and report for Discord agent profiles. Change the language for one temporary profile in Discord. Confirm APEX shows its ID, new language, and version.

Estimated Time: 30 minutes.

### Objectives

In this lab, you will:

- Create the `DISCORD_LAB` workspace and `DISCORD_APEX` database schema from APEX Administration Services.
- Grant the report schema read-only access to the six workshop examples and one temporary agent.
- Build an interactive report and confirm that a Discord edit appears in the same database row.

### Prerequisites

- Finish Labs 1 through 4. Confirm the bot runs and the six `WORKSHOP_DEMO` profiles from Lab 3 remain in `ADMIN.AGENT_PROFILES`.
- Know the `ADMIN` password set in Lab 1 and have access to the OCI Console or Database Actions.
- The Lab 2 bot ZIP is on Compute at `/tmp/hackathon-bot.zip`. Lab 2 extracted it to `/home/opc/hackathon-bot`.
- The Discord test server and bot used in Lab 4 are available.

## Task 1: Open APEX and Create the Workspace

1. Sign in to OCI. Select the Lab 1 region and compartment. Open **Oracle AI Database** > **Autonomous AI Database**. Select the bot database.

2. On the database details page, find **APEX instance**. Select its name, then select **Launch APEX**. Or open **Database actions** > **View all database actions** > **Development** > **APEX**.

3. Sign in with the `ADMIN` username and the database password from Lab 1. If APEX displays **Select a Workspace**, select **Administration Services**.

4. Select **Create Workspace**. In **Database User**, enter `DISCORD_APEX`. Create a strong, unique password as in Lab 1. Do not reuse the `ADMIN` password or a sample from the guide. Save it in your password manager. In **Workspace Name**, enter `DISCORD_LAB`, then create the workspace.

    APEX creates the workspace and its database schema together. APEX does not allow `ADMIN` in a workspace.

5. Sign out. Open APEX again and sign in with `DISCORD_APEX` and its password. Select `DISCORD_LAB`, then open **App Builder**. If prompted, enter the workspace, username, and password.

    The App Builder page displays **Create**. If the workspace already exists, continue from this step.

## Task 2: Grant the Report Read Access to Agent Profiles

`ADMIN` owns the six workshop examples. The read-only view lets `DISCORD_APEX` see those examples and one temporary profile, without access to other agents.

1. Use `lab5-apex-demo` as the temporary name. Search for it in the Discord server first. If it exists, choose a unique name. Replace `lab5-apex-demo` with your choice in the SQL script.

2. After deploying the updated bot package from Lab 2, display its SQL script on Compute:

    ```sh
    <copy>
    cat /home/opc/hackathon-bot/scripts/workshop-agent-report.sql
    </copy>
    ```

3. Open **Database Actions** > **SQL Worksheet** as `ADMIN`. First confirm that all six examples are present:

    ```sql
    <copy>
    SELECT COUNT(*) AS demo_agents
    FROM admin.agent_profiles
    WHERE owner_user_id = 'WORKSHOP_DEMO';
    </copy>
    ```

    The result is `6`. Copy the Step 2 script into the worksheet and select **Run Script**. Update its name first if you chose another one.

4. Sign in to APEX as `DISCORD_APEX`. Open **SQL Workshop** > **SQL Commands** and run:

    ```sql
    <copy>
    SELECT COUNT(*) AS report_agents
    FROM admin.workshop_agent_report_v;
    </copy>
    ```

    The result is `6`. `DISCORD_APEX` can now read the view.

## Task 3: Build the Interactive Report

1. In **App Builder**, select **Create**. Name the application `Agent Explorer` and choose `DISCORD_APEX` as its parsing schema. Keep authentication enabled.

2. Open the application, select **Create Page** > **Interactive Report**, name the page `Agents`, and leave **Include Form Page** disabled.

3. Choose **Local Database** > **SQL Query** and enter this query:

    ```sql
    <copy>
    SELECT name, capability, language, version_no, updated_at, agent_id
    FROM admin.workshop_agent_report_v;
    </copy>
    ```

4. Select **Create Page**, then **Run Page**. Search for `demo-help-desk` and confirm its language is `auto`. Clear the search, filter `LANGUAGE` to `es`, and confirm three examples appear. Remove the filter before continuing.

## Task 4: Verify a Discord Edit in APEX

1. In Discord, open `/agent` and select **Create agent**. Enter the chosen temporary name, select **General assistant**, choose **Match user language**, and save. Confirm Discord labels the profile **Your agent**.

2. Refresh the APEX report and search for the temporary name. Record `AGENT_ID` and `VERSION_NO`. The row shows `auto` and version `1`.

3. In Discord, open the temporary agent, select **Edit**, change its language to **English**, and save once. Reopen the profile and confirm Discord shows English.

4. Refresh the APEX page and find the same row. Confirm `AGENT_ID` matches your note. `LANGUAGE` shows `en` and `VERSION_NO` shows `2`.

5. In Discord, delete the temporary agent. Clear the APEX filters and refresh the report. The temporary row disappears and the six workshop examples remain.

## Acknowledgements

- Authors: Cyrce Salinas Rojas and Ilan Gómez Guerrero
- Last Updated: Cyrce Salinas Rojas, November 2026
- Learn More: [Create Oracle APEX Workspaces in Autonomous AI Database](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/apex-create-workspace.html), [Access Oracle APEX Administration Services](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/apex-access-admin-services.html), [Create a page in App Builder](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/creating-pages.html)
