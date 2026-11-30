# Lab 4: Run the Bot as a Service and Verify Its Features

## Introduction

Use the included production installer to check configuration, register commands, and run the bot under systemd. Then verify Discord, database features, Nginx, and service logs.

Estimated Time: 30 minutes.

### Objectives

In this lab, you will:

- Run automated preflight, tests, LiveLabs checks, command registration, and service installation.
- Confirm the Nginx HTTPS proxy and Discord interaction handshake.
- Test all nine bot commands, mentions, file handling, memory isolation, and agent behavior with the six demo profiles loaded and a participant-owned agent.
- Review service status, logs, and restart behavior.
- Confirm that the Lab 3 agent profiles remain available after the service restart for the Lab 5 APEX report.

### Prerequisites

- Completion of Labs 1 through 3.
- A PAR, Discord app, OpenRouter settings, database wallet, private schemas, LiveLabs vectors, and reserved IP certificate.
- The reserved Compute public IPv4 address and a valid, renewed Let’s Encrypt IP certificate.
- A private Discord server where you can test all bot features.

## Task 1: Run Automated Production Setup

1. Confirm that the Object Storage link in Lab 2 downloads the ZIP. Confirm the ZIP contains the approved source package and has no `.env`, wallet, credentials, private keys, or `node_modules`.

2. Set `opc` as the owner of `.env`, restrict the file to that user, and confirm that the application user can read it. Do not print the file contents.

    ```sh
    <copy>
    sudo chown opc:opc /home/opc/hackathon-bot/.env
    chmod 600 /home/opc/hackathon-bot/.env
    stat -c '%a %U %n' /home/opc/hackathon-bot/.env
    sudo -u opc test -r /home/opc/hackathon-bot/.env && echo '.env is readable by opc'
    </copy>
    ```

    The output must show mode `600`, owner `opc`, and `.env is readable by opc`.

3. Stop the foreground process from Lab 3 with `Ctrl+C`. Run the production setup from the application directory.

    ```sh
    <copy>
    cd /home/opc/hackathon-bot
    npm run setup:production
    </copy>
    ```

    The installer checks configuration and database access, runs the tests, refreshes LiveLabs, and registers the nine commands. It then installs or updates the systemd unit, starts the service, and shows recent logs. If a previous unit exists, the installer saves a copy as `discord-example.service.previous`.

## Task 2: Inspect the Service and Nginx

1. Display the generated unit. Confirm that its `ExecStart` command uses the absolute Node.js path recorded in Lab 1.

    ```sh
    <copy>
    sudo systemctl cat discord-example.service
    sudo systemctl is-active discord-example.service
    sudo systemctl is-enabled discord-example.service
    </copy>
    ```

    If the executable path in `ExecStart` differs from the path recorded in Lab 1, edit the unit with `sudo systemctl edit --full discord-example.service`. Change only the Node.js executable path and keep the remaining command arguments. Then reload systemd and restart the service:

    ```sh
    <copy>
    sudo systemctl daemon-reload
    sudo systemctl restart discord-example.service
    sudo systemctl is-active discord-example.service
    </copy>
    ```

    ![Review the generated systemd unit and confirm the service is active and enabled](./images/lab-4-systemd-unit-status.png)

2. Review the current logs and confirm the bot reports `Listening on port 3000`.

    ```sh
    <copy>
    sudo journalctl -u discord-example.service --since '5 minutes ago' --no-pager
    sudo ss -ltnp | grep ':3000'
    </copy>
    ```

    Confirm that the service is active and that Node is listening on port `3000` before continuing.

    ![Confirm that the systemd service is listening on port 3000](./images/lab-4-01-confirm-service-listening.png)

3. Confirm Nginx is active and can proxy to the bot on port 3000. From the Compute host, check the service and configuration if requests fail.

    ```sh
    <copy>
    sudo systemctl is-active nginx
    sudo nginx -t
    sudo journalctl -u nginx -n 40 --no-pager
    </copy>
    ```

    ![Confirm that Nginx is active and its configuration is valid](./images/lab-4-02-confirm-nginx-active.png)

## Task 3: Verify the Discord Endpoint and Bot Features

1. In the Discord Developer Portal, confirm that **Interactions Endpoint URL** remains set to `https://<your-public-ip>/interactions`, using the reserved IP from Lab 1. Lab 2 saved and verified this URL while the bot was running in the foreground. The systemd service now handles the same endpoint.

2. In the private test server, enter `/` and confirm that the registered bot commands appear.

    ![View the registered bot commands in Discord](./images/lab-4-03-view-available-discord-commands.png)

    Run `/ask` with a short learning question and confirm that the bot responds.

    ![Confirm that the bot responds to the ask command](./images/lab-4-04-test-ask-command.png)

    Mention the bot in a message and confirm that it responds once.

    ![Confirm that the bot responds to a Discord mention](./images/lab-4-05-test-bot-mention.png)

3. Run `/research` with a non-sensitive topic. Confirm the response contains source links.

    ![Confirm that the research response includes cited sources](./images/lab-4-06-confirm-research-sources.png)

4. Run `/study`. Select **Guide: Create a study guide**, enter a non-sensitive topic, and submit the command.

    ![Select the Guide action for the study command](./images/lab-4-07-select-study-guide.png)

    ![Enter a topic for the study guide](./images/lab-4-08-enter-study-topic.png)

    Confirm that the bot returns the study guide as a Markdown attachment.

    ![Confirm that the bot created the study guide](./images/lab-4-09-confirm-study-guide.png)

5. Run `/study` again with a non-sensitive PDF, TXT, Markdown, CSV, or JSON file. The file must not exceed 8 MB. Select **Exam: Practice with a five-question quiz**, submit the command, and answer the questions.

    ![Attach a non-sensitive file to the study command](./images/lab-4-10-attach-study-file.png)

    ![Select the Exam action for the study command](./images/lab-4-11-select-study-exam.png)

    ![Answer one of the five study exam questions](./images/lab-4-12-answer-study-exam.png)

6. Run `/oci` with one of its supported topics: Oracle AI Database, GoldenGate, AI Lakehouse, or Deep Trust AI. Enter a technical question about the selected topic and submit the command.

    ![Select a supported topic for the oci command](./images/lab-4-13-select-oci-topic.png)

    ![Enter a technical question for the selected OCI topic](./images/lab-4-14-enter-oci-question.png)

    Confirm that the response uses the selected topic. A long response can arrive as a Markdown attachment.

    ![Confirm the OCI response and Markdown attachment](./images/lab-4-15-confirm-oci-response.png)

7. Run `/ai-db` with AI Vector Search or Select AI. Confirm that the response focuses on the selected Oracle AI Database topic.

8. Run `/db` and select **Check the bot connection to ADB**. Confirm the connection is available. Private agent, memory, and LiveLabs tables are not shown in generic `/db` discovery.

    Run `/memory`, choose **List notes**, and confirm the note you created in Lab 3 appears only to you. Do not add private information to the workshop server.

9. Enter `/live`, then select `/livelabs query` from the command list.

    ![Select the livelabs query command in Discord](./images/lab-4-29-select-livelabs-command.png)

    In `query`, describe the Oracle product or skill you want to learn. For example, enter `I want to learn how to use OCI Object Storage`, then submit the command.

    ![Enter a natural-language learning goal for LiveLabs search](./images/lab-4-30-enter-livelabs-query.png)

    Confirm that the bot returns semantically relevant workshop titles and descriptions. Select a blue title and verify that it opens the corresponding LiveLabs workshop.

    ![Review LiveLabs matches with direct workshop links](./images/lab-4-31-review-livelabs-matches.png)

10. Enter `/agent` and submit the command. Confirm that the private Agent Center displays **Run agent**, **Create agent**, and **Browse agents**.

    ![Open the Agent Center with the agent command](./images/lab-4-16-open-agent-center.png)

    ![View the private Agent Center controls](./images/lab-4-17-view-agent-center.png)

11. First verify an example loaded in Lab 3. Select **Browse agents**, choose **Search**, and search for `demo-help-desk`. Confirm the name appears with the **Community** label. Open its details and confirm that **Run** and **Back** are available. Select **Run**, ask `¿Para qué sirve una clave primaria?`, and confirm that the bot replies in the server channel.

    If `demo-help-desk` is missing, stop this check and review the Lab 3 verification and the database configured for the bot. Do not create this example manually; that would hide a failed database-read check.

12. Return to `/agent` and select **Create agent**. Use a unique name such as `lab4-tutor-<suffix>`; if the name is already in use, choose another short suffix. Enter the goal `Ayudar a repasar conceptos de bases de datos.` and a brief response style. Select the **General assistant** preset, review the preview, and save the agent.

    ![Enter the new agent profile details](./images/lab-4-18-create-agent-profile.png)

    ![Select the agent preset and response language](./images/lab-4-19-select-agent-preset-language.png)

    ![Review the agent profile before saving](./images/lab-4-20-preview-agent.png)

    ![Confirm that the agent was saved](./images/lab-4-21-confirm-agent-saved.png)

13. Browse agents and search for the new profile. Confirm it is labeled **Your agent**. Open its details, select **Test privately**, and ask `¿Para qué sirve una clave primaria?`. Confirm Discord indicates **Only you can see this**.

14. From the profile details, select **Edit**. Change the goal exactly to `Ayudar a repasar claves primarias con ejemplos.` and save. Close the Agent Center, open `/agent` again, search for the profile, and confirm its details show the edited goal. This verifies that the update persisted.

    ![Confirm the private agent test response](./images/lab-4-22-confirm-private-agent-test.png)

    ![Edit a field in the saved agent profile](./images/lab-4-23-edit-agent.png)

15. Select **Run agent**, choose the participant-owned profile, and ask `¿Para qué sirve una clave primaria?`. Confirm that the response appears in the server channel.

    ![Select the saved agent to run](./images/lab-4-24-select-agent-to-run.png)

    ![Confirm the normal agent response in the server channel](./images/lab-4-25-confirm-public-agent-run.png)

16. Browse agents, search for the participant-owned profile, and open its details. Confirm the name before selecting **Delete**, then confirm deletion. Search for the exact name again and confirm that no result is returned.

    ![Browse the available agents](./images/lab-4-26-browse-agents.png)

    ![Review the selected agent details](./images/lab-4-27-view-agent-details.png)

    ![Confirm permanent deletion of the workshop test agent](./images/lab-4-28-delete-agent.png)

## Task 4: Check a Service Restart

1. Restart the service and confirm it returns to the running state. This checks that systemd can bring the bot back after a stop or host maintenance.

    ```sh
    <copy>
    sudo systemctl restart discord-example.service
    sudo systemctl is-active discord-example.service
    sudo journalctl -u discord-example.service -n 20 --no-pager
    </copy>
    ```

2. In Discord, open `/agent`, browse agents, and search for `demo-help-desk` again. Confirm it appears as **Community** after the restart. This checks that the bot can reload the Lab 3 database profile.

3. In Database Actions, connect as `ADMIN` and run this query to confirm that the six example profiles intended for the Lab 5 APEX report remain in `ADMIN.AGENT_PROFILES`:

    ```sql
    <copy>
    SELECT name, preset, language
    FROM admin.agent_profiles
    WHERE owner_user_id = 'WORKSHOP_DEMO'
    ORDER BY name;
    </copy>
    ```

    Confirm these six rows are returned:

    | NAME | PRESET | LANGUAGE |
    | --- | --- | --- |
    | demo-cloud-research | researcher | en |
    | demo-guia-oci | general | es |
    | demo-help-desk | general | auto |
    | demo-investiga-datos | researcher | es |
    | demo-study-coach | study_coach | en |
    | demo-tutor-sql | tutor | es |

    The three rows with `LANGUAGE = 'es'` should be available for the Lab 5 Spanish-language report. During technical workshop validation, compare all 13 stored fields for these six rows with the Lab 3 baseline, including `VERSION_NO`, `CREATED_AT`, and `UPDATED_AT`; they should be unchanged.

## Acknowledgements

- Authors: Cyrce Salinas Rojas and Ilan Gómez Guerrero
- Last Updated: Ilan Gómez Guerrero, November 2026
