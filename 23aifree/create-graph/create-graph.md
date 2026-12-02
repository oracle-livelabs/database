# Setup

## Introduction

You will be creating an Operational Property Graph inside of Graph Studio, one of the applications that's available in Autonomous AI Database.

Estimated Time: 10 minutes

### Objectives

In this lab, you will:

* Open up Graph Studio
* Create an Operational Property Graph

### Prerequisites

This lab assumes you have:

* Access to an Oracle Autonomous AI Database
* The bank\_accounts and bank\_transfers tables exist.

<!-- <if type="livelabs">
Watch the video below for a quick walk-through of the lab. The lab instructions on the left might not match the workshop you are currently in, but the steps in the terminal on the right remain the same.
[Change password](videohub:1_x4hgmc2i)
</if> -->

## Task 1: Setup materials

These files we will not be using throughout the lab, but are available if you would like to see what commands we chose to create the schema with (CreateKeys.sql) or the data that populates the tables that we've created (BANK\_ACCOUNTS.csv and BANK\_TRANSFERS.csv).

1. Click [this link](https://objectstorage.us-ashburn-1.oraclecloud.com/p/J3-_Q3MMvb_J03-lN4o-eDtcJP0nGQC1OQaQkh3OUXab69VaXJuI1KSa8ZsB2vE1/n/oradbclouducm/b/OperationalPropertyGraphs/o/26ai-property-graph.zip) to download the zip file with our property graph setup materials.

2. Unzip the files. You should see these files available.

    ![Content of the zip file](images/1-unzip.png)

3. Here is a diagram representing the tables that will underlying the Operational Property Graph that we will be creating.

    | Name | Null? | Type |
    | ------- |:--------:| --------------:|
    | ID | NOT NULL | NUMBER|
    | NAME |  | VARCHAR2(4000) |
    | BALANCE |  | NUMBER |
    {: title="BANK_ACCOUNTS"}

    | Name | Null? | Type |
    | ------- |:--------:| --------------:|
    | TXN_ID | NOT NULL | NUMBER|
    | SRC\_ACCT\_ID |  | NUMBER |
    | DST\_ACCT\_ID |  | NUMBER |
    | DESCRIPTION |  | VARCHAR2(4000) |
    | AMOUNT |  | NUMBER |
    {: title="BANK_TRANSFERS"}

## Task 2: Create the Property Graph

1. Click **View Login Info** on your LiveLabs reservation.

    ![Clicking for login info in LiveLabs](images/view-login-info.png)

2. Under **Environment Details**, click the Graph Studio URL.

    ![Locating the Graph Studio URL](images/graph-studio-url-v3.png)

3. Sign into Graph Studio as `graphuser` with the reservation's graphuser password.

    ![Signing into Graph Studio](images/graph-studio-login-v2.png)

4. Open **Navigation** and choose **Modeler**.

    ![Choose Modeler](images/modeler.png)

5. In **Settings**, turn off **Auto-name New Graphs** if it is on. This lets you use the name required by the next lab.

    ![Modeler Settings panel with the Auto-name New Graphs toggle](images/modeler-settings-autoname.png)

6. Click **New Graph**.

   ![New graph](images/create-new-graph.png)

7. The graph tab, `UNTITLED`, is ready for input so enter `bank_graph`, and press **Enter**. Graph Studio displays the name as `BANK_GRAPH`.

    ![Name the new graph](images/name-graph.png)

8. Click **Generate from Foreign Keys**.

    ![Generate from Foreign Keys](images/generate-keys.png)

9. Under `GRAPHUSER`, select only `BANK_ACCOUNTS` and `BANK_TRANSFERS`, then click **Generate**.

    ![Generate from Foreign Keys with BANK_ACCOUNTS and BANK_TRANSFERS selected](images/graphstudio-generate-foreign-keys.png)

10. Confirm the model shows one vertex table, `BANK_ACCOUNTS`, and one edge table, `BANK_TRANSFERS`.

    ![Generated model with one vertex table and one edge table](images/graphstudio-generated-model.png)

11. Click **Create Graph** once. Wait until the graph is ready; the button changes to **Update Graph**.

    ![Graph Studio Modeler showing BANK_GRAPH with one vertex and one edge](images/graphstudio-graph-created.png)

12. Open **Navigation**, choose **Graphs**, and confirm that `BANK_GRAPH` appears with owner `GRAPHUSER`.

    ![Graphs list showing BANK_GRAPH owned by GRAPHUSER](images/graphstudio-graphs-list-v2.png)

You may now proceed to the next lab.

## Learn More

* [Introducing Oracle AI Database 26ai: Next-Gen AI-Native Database for All Your Data](https://blogs.oracle.com/database/post/oracle-announces-oracle-ai-database-26ai)

## Acknowledgements

* **Author** - Kaylien Phan, William Masdon
* **Contributors** - David Start, Renée Wikestad
* **Last Updated By/Date** - Denise Myrick, November 2026
