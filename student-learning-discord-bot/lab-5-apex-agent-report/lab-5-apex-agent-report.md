# Lab 5: Build an APEX Report for Discord Agents

## Introduction

Create an Oracle APEX workspace and report for Discord agent profiles. Change the language for one temporary profile in Discord. Confirm APEX shows its ID, new language, and version.

Estimated Time: 30 minutes.

### Objectives

In this lab, you will:

- Create the `DISCORD_LAB` workspace and `DISCORD_APEX` database schema from Database Actions > APEX Workspaces.
- Grant the report schema read-only access to all agent profiles in `ADMIN.AGENT_PROFILES`.
- Build an interactive report and confirm that a Discord edit appears in the same database row.

### Prerequisites

- Finish Labs 1 through 4. Confirm the bot runs and the six `WORKSHOP_DEMO` profiles from Lab 3 remain in `ADMIN.AGENT_PROFILES`.
- Know the `ADMIN` password set in Lab 1 and have access to the OCI Console or Database Actions.
- The Lab 2 bot ZIP is on Compute at `/tmp/hackathon-bot.zip`. Lab 2 extracted it to `/home/opc/hackathon-bot`.
- The Discord test server and bot used in Lab 4 are available.

## Task 1: Create the APEX Workspace from Database Actions

1. Sign in to OCI. Select the Lab 1 region and compartment. Open **Oracle AI Database** > **Autonomous AI Database** and select the bot database.

2. On the database details page, select **Database actions** > **View all database actions**.

    ![Open all database actions for the bot database](./images/lab-5-01-open-database-actions.png)

3. In the Database Actions launchpad, select **Administration** and then **APEX Workspaces**.

    ![Open the Administration section in Database Actions](./images/lab-5-02-database-actions-launchpad.png)

    ![Select APEX Workspaces from the Administration section](./images/lab-5-03-select-apex-workspaces.png)

4. On the **APEX Workspaces** page, select **Create Workspace**.

    ![Create an APEX workspace](./images/lab-5-04-create-workspace-button.png)

5. Enter the workspace and schema details:

    - **Workspace name:** `DISCORD_LAB`
    - **Database schema:** select **Create new schema**
    - **Schema name:** `DISCORD_APEX`
    - **Schema password** and confirmation: create a strong, unique password
    - **Workspace username:** `DISCORD_APEX`
    - **Workspace password:** create a strong, unique password

    The schema password and workspace password are separate credentials. Save both in your password manager. Select **Create** when the fields are complete.

    ![Enter the APEX workspace, schema, and user details](./images/lab-5-05-enter-workspace-details.png)

6. Confirm that the `DISCORD_LAB` workspace appears on the APEX Workspaces page.

    ![Confirm that the DISCORD_LAB workspace was created](./images/lab-5-06-confirm-workspace-created.png)

7. Select `DISCORD_LAB` when the APEX page asks you to choose a workspace. If prompted to sign in, use the workspace username `DISCORD_APEX` and the workspace password from Step 5. Open **App Builder**. The page should display **Create**.

    ![Select the DISCORD_LAB workspace in APEX](./images/lab-5-07-select-apex-workspace.png)

## Task 2: Grant the Report Read Access to Agent Profiles

The view exposes the selected profile columns for every row in `ADMIN.AGENT_PROFILES`. Any Discord agents already in the table, and any added later, appear in the view.

1. After creating the `DISCORD_LAB` workspace in Task 1, open **Database Actions** > **SQL Worksheet** as `ADMIN`. Run this script to create the read-only report view and grant `DISCORD_APEX` access to it:

    ```sql
    <copy>
    CREATE OR REPLACE VIEW admin.workshop_agent_report_v AS
    SELECT agent_id,
           name,
           capability,
           language,
           version_no,
           updated_at
    FROM admin.agent_profiles
    WITH READ ONLY;

    GRANT SELECT ON admin.workshop_agent_report_v TO discord_apex;
    </copy>
    ```

    ![Create the read-only view and grant access to DISCORD_APEX](./images/lab-5-08-create-report-view.png)

2. In **Database Actions** > **SQL Worksheet**, run this query as `ADMIN` to check how many agent profiles the view returns:

    ```sql
    <copy>
    SELECT COUNT(*) AS report_agents
    FROM admin.workshop_agent_report_v;
    </copy>
    ```

    The result is at least `6` for the workshop examples. It may be higher if other agent profiles already exist. The APEX report in Task 3 also confirms that `DISCORD_APEX` can read the view.

    ![Example count when the table contains the six workshop profiles](./images/lab-5-09-confirm-six-report-rows.png)

3. Optionally query the view to inspect its rows. Run this as `ADMIN`:

    ```sql
    <copy>
    SELECT name, capability, language, version_no, updated_at, agent_id
    FROM admin.workshop_agent_report_v;
    </copy>
    ```

    ![Review the agent rows returned by the report view](./images/lab-5-10-review-agent-rows.png)

## Task 3: Build the Interactive Report

1. In the APEX workspace, open **App Builder** and select **Create**.

    ![Open App Builder](./images/lab-5-11-open-app-builder.png)

    ![Start creating an APEX application](./images/lab-5-12-start-apex-application.png)

2. Name the application `Agent Explorer`, then select **Create Application**. Keep the default authentication enabled.

    ![Name and create the Agent Explorer application](./images/lab-5-13-name-apex-application.png)

3. From the application home page, select **Create Page**. Choose **Interactive Report** and select **Next**.

    ![Open Create Page from the application home page](./images/lab-5-14-open-create-page.png)

    ![Choose the Interactive Report page type](./images/lab-5-15-select-interactive-report.png)

4. Name the page `Agents` and leave **Include Form Page** disabled. Set **Data Source** to **Local Database** and **Source Type** to **SQL Query**. Enter the query and select **Create Page**:

    ```sql
    <copy>
    SELECT name, capability, language, version_no, updated_at, agent_id
    FROM admin.workshop_agent_report_v;
    </copy>
    ```

    ![Configure the Agents interactive report with its SQL query](./images/lab-5-16-configure-interactive-report.png)

5. In Page Designer, confirm the `Agents` region uses the report query, then select **Run Page**.

    ![Review the report query in Page Designer and run the page](./images/lab-5-17-review-report-source.png)

6. If the report page says no columns are selected for display, use **Actions** > **Columns**. Move all six columns to **Display in Report** and select **Apply**.

    ![The report can initially show no visible columns before they are selected](./images/lab-5-18-report-needs-visible-columns.png)

    ![Open the Columns option in the report Actions menu](./images/lab-5-19-open-report-columns.png)

    ![Add all six report columns to Display in Report](./images/lab-5-20-select-report-columns.png)

    ![Confirm the report displays agent profiles](./images/lab-5-21-agent-report.png)

7. Search for `demo-help-desk` and confirm its language is `auto`. Clear the search, filter `LANGUAGE` to `es`, and confirm the Spanish workshop examples appear. Other matching profiles may also appear. Remove the filter before continuing.

## Task 4: Verify a Discord Edit in APEX (Optional)

1. Open `/agent` and select **Create agent**. Enter a globally unique name, add a short **Goal** such as `Demo`, and select **General assistant**. Submit the form.

    ![Create a Discord agent with a unique name and the General assistant preset](./images/lab-5-22-create-discord-agent.png)

2. If you created a new agent, review its preview. The initial language is **English** and the version is `1`; select **Save**.

    ![Save the new Discord agent from its preview](./images/lab-5-23-preview-discord-agent-redacted.png)

3. Refresh the APEX report and search for the agent name. Record `AGENT_ID`, `LANGUAGE`, and `VERSION_NO`. A new agent should appear with language `en` and version `1`; for an existing agent, record its current values.

    ![Confirm the new Discord agent appears in the APEX report](./images/lab-5-24-agent-visible-in-apex.png)

4. In Discord, open the agent details and select **Edit**. Change the name to a new globally unique name, such as appending `v2`, and set the language to **Match user language**. Submit the changes and select **Save** in the preview.

    ![Open the Discord agent edit controls](./images/lab-5-25-open-agent-edit.png)

    ![Edit the agent name](./images/lab-5-26-edit-agent-name.png)

    ![Preview and save the updated agent with Match user language](./images/lab-5-27-preview-agent-changes.png)

5. Refresh the APEX report and find the row by the `AGENT_ID` you recorded. Confirm the name has been updated, and the language is `auto` corresponding the the "Match Language Option".

    ![Confirm the same agent row reflects the Discord edit](./images/lab-5-28-confirm-agent-update-in-apex.png)

6. If you created an agent for this lab, you can delete it in Discord. Clear the APEX filters and refresh the report. If you used an existing agent, leave it in place; the other profiles remain visible in the report.

## Task 5: Remove the Five Workshop Community Agents

After completing the APEX checks, remove the five Lab 3 Community examples that are not needed for the Lab 4 health check. Discord marks these profiles as Community, so remove them from the database as `ADMIN` in Database Actions. This cleanup keeps `demo-help-desk`, which Lab 4 uses to verify the bot can read a Community agent.

1. Open **Database Actions** > **SQL Worksheet** as `ADMIN`. Review the five profiles that will be removed:

    ```sql
    <copy>
    SELECT owner_user_id, name
    FROM admin.agent_profiles
    WHERE owner_user_id = 'WORKSHOP_DEMO'
      AND name IN (
        'demo-cloud-research',
        'demo-oci-guide',
        'demo-data-researcher',
        'demo-study-coach',
        'demo-sql-tutor'
      )
    ORDER BY name;
    </copy>
    ```

    ![Review the five Community agents selected for cleanup](./images/lab-5-29-review-community-agent-cleanup.png)

    Confirm the result lists only the five workshop examples above.

2. Run this statement as `ADMIN` to remove those five profiles:

    ```sql
    <copy>
    DELETE FROM admin.agent_profiles
    WHERE owner_user_id = 'WORKSHOP_DEMO'
      AND name IN (
        'demo-cloud-research',
        'demo-oci-guide',
        'demo-data-researcher',
        'demo-study-coach',
        'demo-sql-tutor'
      );

    COMMIT;
    </copy>
    ```

    ![Delete five workshop Community agent profiles and confirm five rows were deleted](./images/lab-5-30-delete-community-agents.png)

3. Confirm the five profiles are gone. This query should return no rows:

    ```sql
    <copy>
    SELECT name
    FROM admin.agent_profiles
    WHERE owner_user_id = 'WORKSHOP_DEMO'
      AND name IN (
        'demo-cloud-research',
        'demo-oci-guide',
        'demo-data-researcher',
        'demo-study-coach',
        'demo-sql-tutor'
      );
    </copy>
    ```

    ![Verify the five workshop Community agent profiles were removed](./images/lab-5-31-verify-community-agent-cleanup.png)

    The `demo-help-desk` profile remains available in Discord as a Community agent.

## Acknowledgements

- Authors: Cyrce Salinas Rojas and Ilan Gómez Guerrero
- Last Updated: Cyrce Salinas Rojas, November 2026
- Learn More: [Create Oracle APEX Workspaces in Autonomous AI Database](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/apex-create-workspace.html), [Access Oracle APEX Administration Services](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/apex-access-admin-services.html), [Create a page in App Builder](https://docs.oracle.com/en/database/oracle/apex/24.2/htmdb/creating-pages.html)
