# Operational Property Graphs Example with SQL/PGQ in Oracle AI Database

## Introduction

In this lab you will query the newly created graph (`bank_graph`) using SQL/PGQ, an extension in SQL:2023.

Estimated Time: 30 minutes.
​
### Objectives

Learn how to:

- Import and run a notebook that queries `BANK_GRAPH` with SQL/PGQ.
- Load the graph into memory and run graph analytics on account relationships.​

### Prerequisites

This lab assumes:

- The database user exists and has the right roles and privileges.
- A property graph, named `bank_graph` has been created.

<!-- <if type="livelabs">
Watch the video below for a quick walk-through of the lab.
[Change password](videohub:1_ovgflc5c)
</if> -->

## Task 1: Import the notebook

 You can import a notebook that has the graph queries and analytics. Each paragraph in the notebook has an explanation.  You can review the explanation, and then run the query or analytics algorithm.

  [Click here to download the notebook](https://objectstorage.us-ashburn-1.oraclecloud.com/p/HumxEAuTIN5IyHEDRS2WZVuL9NEydm3cT84HVRBjK2vIBqPlc967wo0qM7vZ1aWM/n/oradbclouducm/b/OperationalPropertyGraphs/o/BANK_GRAPH_26ai_alg.dsnb) and save it to a folder on your local computer.  This notebook includes graph queries and analytics for the BANK_GRAPH graph.

 1. Click the **Notebook** icon.

    ![Click the notebook icon](images/notebook-menu.png " ")

2. Import a notebook by clicking on the **Import** icon on the far right.

    ![Click the notebook icon and import the notebook.](images/import-notebook-button-v2.png " ")

3. Select or drag and drop the notebook and click **Import**.

    ![Select the notebook to import and click on Import.](images/task3step2-v1.png " ")

    A dialog pops up named **Compute Environment**. It will disappear when the compute environment finishes attaching, usually in less than one minute. Or you can click **Close** to close the dialog and start working on your environment. Note that you will not be able to run any paragraph until the environment finishes attaching.

    ![Compute Environment dialog while the environment attaches](images/notebook-compute-environment.png " ")
​
## Task 2: Query bank_graph
​
In this task we will run queries using SQL/PGQ's GRAPH_TABLE operator, MATCH clause, and COLUMNS clause. The GRAPH\_TABLE operator enables you to query the property graph by specifying a graph pattern to look for and return the results as a set of columns. The MATCH clause lets you specify the graph patterns, and the COLUMN clause lists the query output columns. Everything else is existing SQL syntax.

A common query in analyzing money flows is to see if there is a sequence of transfers that connect one source account to a destination account. We'll be demonstrating that sequence of transfers in standard SQL.

> **Note:** We created the graph using the Graph Studio modeler. This SQL statement shows how to create it wherever SQL queries are supported.
>
> ```sql
> %sql
> CREATE PROPERTY GRAPH BANK_GRAPH
> VERTEX TABLES (
>     BANK_ACCOUNTS
>     KEY (ID)
>     PROPERTIES (ID, Name, Balance)
> )
> EDGE TABLES (
>     BANK_TRANSFERS
>     KEY (TXN_ID)
>     SOURCE KEY (src_acct_id) REFERENCES BANK_ACCOUNTS(ID)
>     DESTINATION KEY (dst_acct_id) REFERENCES BANK_ACCOUNTS(ID)
>     PROPERTIES (src_acct_id, dst_acct_id, amount)
> )
> ```

1. Let's use SQL to find the **top 10 accounts by number of transfers** the account has received. Run the paragraph with the following query.

    ```
    <copy>
    %sql
    SELECT acct_id, COUNT(1) AS Num_Transfers
    FROM graph_table ( BANK_GRAPH
        MATCH (src) - [IS BANK_TRANSFERS] -> (dst)
        COLUMNS ( dst.id AS acct_id )
    ) GROUP BY acct_id ORDER BY Num_Transfers DESC FETCH FIRST 10 ROWS ONLY;
    </copy>
    ```

    ![Most incoming transfers accounts](images/notebook-top10-incoming.png)
​
    We see that accounts **387** and **934** have a high number of incoming transactions.

2.  What if we want to find the accounts where money was simply passing through? Let's find the **top 10 accounts in the middle of a 2-hop chain** of transfers.

    ```
    <copy>
    %sql
    SELECT acct_id, COUNT(1) AS Num_In_Middle
    FROM graph_table ( BANK_GRAPH
        MATCH (src) - [IS BANK_TRANSFERS] -> (via) - [IS BANK_TRANSFERS] -> (dst)
        COLUMNS ( via.id AS acct_id )
    ) GROUP BY acct_id ORDER BY Num_In_Middle DESC FETCH FIRST 10 ROWS ONLY;
    </copy>
    ```

    ![Top 10 accounts](images/9-num-conduits.png)
​
3. Note that account **387** shows up again, so let's list **accounts that received a transfer from account 387 in 1, 2, or 3 hops**.

    ```
    <copy>
    %sql
    SELECT account_id1, account_id2
    FROM graph_table(BANK_GRAPH
        MATCH (v1)-[IS BANK_TRANSFERS]->{1,3}(v2)
        WHERE v1.id = 387
        COLUMNS (v1.id AS account_id1, v2.id AS account_id2)
    );
    </copy>
    ```

    ![Accounts that received a transfer](images/10-transfers-to-387.png)

4. We looked at accounts with the most incoming transfers and those which were simply conduits. Now let's query the graph to determine if there are any circular payment chains, i.e. a sequence of transfers that start and end at the same account. First let's check if there are **any 3-hop (triangles) transfers that start and end at the same account**.

    This query lists such accounts, ordered by the number of triangles that start and end with that account.

    ```
    <copy>
    %sql
    SELECT acct_id, COUNT(1) AS Num_Triangles
    FROM graph_table (BANK_GRAPH
        MATCH (src) - []->{3} (src)
        COLUMNS (src.id AS acct_id)
    ) GROUP BY acct_id ORDER BY Num_Triangles DESC;
    </copy>
    ```

    ![3hop triangle transfers](images/11-num-triangles.png)
​
5. We can use the same query but **modify the number of hops** to check if there are **any 4-hop transfers that start and end at the same account**.

    ```
    <copy>
    %sql
    SELECT acct_id, COUNT(1) AS Num_4hop_Chains
    FROM graph_table (BANK_GRAPH
        MATCH (src) - []->{4} (src)
        COLUMNS (src.id AS acct_id)
    ) GROUP BY acct_id ORDER BY Num_4hop_Chains DESC;
    </copy>
    ```
​
    ![4hop transfers](images/12-num-4hop-chains.png)
​
6. Lastly, check if there are **any 5-hop transfers that start and end at the same account** by just changing the number of hops to 5.

    Note that although we are looking for longer chains we reuse the same MATCH pattern with a modified parameter for the desired number of hops. This compactness and expressiveness is a primary benefit of the SQL syntax for graphs in Oracle AI Database.

    ```
    <copy>
    %sql
    SELECT acct_id, COUNT(1) AS Num_5hop_Chains
    FROM graph_table (BANK_GRAPH
        MATCH (src) - []->{5} (src)
        COLUMNS (src.id AS acct_id)
    ) GROUP BY acct_id ORDER BY Num_5hop_Chains DESC;
    </copy>
    ```

    ![5 hop transfers](images/13-num-5hop-chains.png)

7. Now that we know there are 3, 4, and 5-hop cycles, let's list **some (any 10) accounts that had these circular payment chains**.

    ```
    <copy>
    %sql
    SELECT DISTINCT(account_id)
    FROM GRAPH_TABLE(BANK_GRAPH
       MATCH (v1)-[IS BANK_TRANSFERS]->{3,5}(v1)
        COLUMNS (v1.id AS account_id)
    ) FETCH FIRST 10 ROWS ONLY;
    </copy>
    ```
​
    ![Any 10 accounts that have had circular payment chains](images/13-num-3to5hop-chains.png)
​
8.  Let's list the top 10 accounts that have **circular payment chains of 3 to 5 hops** in descending order of the number of such chains.

    ```
    <copy>
    %sql
    SELECT DISTINCT(account_id), COUNT(1) AS Num_Cycles
    FROM graph_table(BANK_GRAPH
        MATCH (v1)-[IS BANK_TRANSFERS]->{3, 5}(v1)
        COLUMNS (v1.id AS account_id)
    ) GROUP BY account_id ORDER BY Num_Cycles DESC FETCH FIRST 10 ROWS ONLY;
    </copy>
    ```
​
    ![Top ten accounts that had circular payment chains](images/14-num-cycles.png)
​
    Note that accounts **135**, **934** and **387** are the ones involved in most of the 3 to 5 hops circular payment chains.
​
9. Any insert, update, or delete on the underlying tables will also be reflected in the property graph.

    Now, let's **insert some more data into BANK\_TRANSFERS**. We will see that when rows are inserted in to the BANK\_TRANSFERS table, the BANK\_GRAPH is updated with corresponding edges.

    ```
    <copy>
    %sql
    INSERT INTO bank_transfers VALUES
    (5002, 39, 934, null, 1000),
    (5003, 39, 135, null, 1000),
    (5004, 40, 135, null, 1000),
    (5005, 41, 135, null, 1000),
    (5006, 38, 135, null, 1000),
    (5007, 37, 135, null, 1000);
    </copy>
    ```

    ![Inserting additional data to BANK_TRANSFERS](images/first-insert-v1.png)

10. Re-run the **top 10 query** to see if there are any changes after inserting rows in BANK\_TRANSFERS.

    ```
    <copy>
    %sql
    SELECT acct_id, count(1) AS Num_Transfers
    FROM GRAPH_TABLE ( bank_graph
    MATCH (src) - [is BANK_TRANSFERS] -> (dst)
    COLUMNS ( dst.id as acct_id )
    ) GROUP BY acct_id ORDER BY Num_Transfers DESC fetch first 10 rows only;
    </copy>
    ```

    ![Re-running query to get top 10 accounts with incoming transfers](images/second-num-transfers.png)

    Notice how accounts **135**, and **934** are now **ahead of 387**.
​
11. In a previous query we saw that accounts 135 and 934 had a number of 4-hop circular payments chains. Let's check if account **39** had any.

    ```
    <copy>
    %sql
    SELECT count(1) Num_4Hop_Cycles
    FROM graph_table(bank_graph
    MATCH (s)-[]->{4}(s)
    WHERE s.id = 39
    COLUMNS (1 as dummy) );
    </copy>
    ```
​
   ​ ![Querying if account 39 had any 4-hop circular payment chains](images/notebook-acct39-4hop-before.png " ")

    **It has zero 4-hop circular payment chains**.
​
12. Let’s **insert more transfers** which create some circular payment chains for account 39.

    We will be adding transfers from accounts 559, 982, and 407 into account 39.

    ```
    <copy>
    %sql
    INSERT INTO bank_transfers VALUES
    (5008, 559, 39, null, 1000),
    (5009, 982, 39, null, 1000),
    (5010, 407, 39, null, 1000);
    </copy>
    ```
  ​
    ![inserting more transfers](images/third-insert.png)
​
13.  Re-run the previous query to see how the new inserts affect the results.

    ```
    <copy>
    %sql
    SELECT count(1) Num_4Hop_Cycles
    FROM graph_table(bank_graph
    MATCH (s)-[]->{4}(s)
    WHERE s.id = 39
    COLUMNS (1 as dummy) );
    </copy>
    ```
  ​
    ![rerun query again](images/num-4hop-cycles2.png " ")

    Notice how we now have **five 4-hop circular payment chains** because the edges of BANK_GRAPH were updated when additional transfers were added to BANK\_TRANSFERS.

14.  We inserted three rows and that resulted in five circular payment chains of length four. Let’s examine why.

    By executing the following query we find the number of **3-hop chains from account 39 to one of the accounts 407, 559, or 982**.

    ```
    <copy>
    %sql
    SELECT s0, a1, a2, a3
    FROM graph_table(bank_graph
    MATCH (s)-[]->(a)-[]->(b)-[]->(c)
    WHERE s.id = 39 and c.id in (559, 982, 407)
    COLUMNS (s.id as s0, a.id as a1, b.id as a2, c.id as a3) );
    </copy>
    ```

    ![rerun query again](images/20-achart.png)

    Note that there are 2 chains from account **39** to account **407** and another 2 from **39** to **559**.

    So when we inserted a transfer from account **407** to account **39** that resulted in **two 4-hop chains**. The same occurs for account **559**. Hence we get **five new 4-hop circular payment chains**.

15. Let's undo the changes and delete the newly inserted rows.

    ```
    <copy>
    %sql
    DELETE FROM bank_transfers
    WHERE txn_id IN (5002, 5003, 5004, 5005, 5006, 5007, 5008, 5009, 5010);
    </copy>
    ```

    ​![undo changes and delete rows](images/21-delete.png)

16. Accounts **387** and **934** have a high number of transactions.

    We are going to start looking at these accounts in detail. Let’s start by **identifying the owner of account 387**.

    ```
    <copy>
    %sql
    select * from bank_accounts where id = 387;
    </copy>
    ```

    ​![owner of account 387](images/owner-of-account387.png)

    Looks like **Antonia Mclachlan** is the owner of this account.

17. What about account 934?

    Let's run the same query but for account **934**.

    ```
    <copy>
    %sql
    select * from bank_accounts where id = 934;
    </copy>
    ```

    ​![owner of account 934](images/owner-of-account934.png)

    The owner of account 934 is **Russell Rivera**.

18. Let’s look at the **circular transfers that originate and terminate at Russell Rivera's account**, and visualize the results.

    We start with the **number of hops equals 4** as specified as []->{4}.

    ```
    <copy>
    %sql
    SELECT *
    FROM graph_table (BANK_GRAPH
        MATCH (src) - []->{4} (src)
        WHERE src.name = 'RUSSELL RIVERA'
        ONE ROW PER STEP ( v1, e1, v2 )
        COLUMNS (src.id AS acct_id, vertex_id(src) as src_id, vertex_id(v1) as v1_id, edge_id(e1) as e1_id, vertex_id(v2) as v2_id )
    )
    </copy>
    ```

    ​![4 hop visualization](images/4-hops.png)

    We see **three circular payment chains 4 hops** in length, that start and end in this account.

19. Now we want to look at the circular payment chains when we change the chain length to be **5 hops**.

    ```
    <copy>
    %sql
    SELECT *
    FROM graph_table (BANK_GRAPH
        MATCH (src) - []->{5} (src)
        WHERE src.name = 'RUSSELL RIVERA'
        ONE ROW PER STEP ( v1, e1, v2 )
        COLUMNS (src.id AS acct_id, vertex_id(src) as src_id, vertex_id(v1) as v1_id, edge_id(e1) as e1_id, vertex_id(v2) as v2_id )
    )
    </copy>
    ```

    ​![5 hop visualization](images/5-hops.png)

    **The number of circular payment chains that start and end in Russell Rivera's account makes it an account we should investigate further.**

20. **Rank accounts with PageRank**

    PageRank measures an account's importance in the directed transfer network. An account receives a higher score when it receives links from other important accounts. This calculation uses the transfer connections; it does not use transfer amounts or measure the total money passing through an account.

    We will save the scores in `BANK_ACCOUNTS.PAGERANK`, expose that column as a vertex property in `BANK_GRAPH`, and use it to highlight accounts in a graph visualization. Run the following paragraphs in order.

    **Add a column for the saved scores**

    Run the following paragraph **once per schema** to add `PAGERANK` to `BANK_ACCOUNTS`. `BINARY_DOUBLE` matches the PageRank algorithm's output type. Existing rows initially have null scores.

    If the column already exists, skip this paragraph and continue with the graph definition. Repeating `ALTER TABLE ... ADD` for the same column raises a duplicate-column error. This step creates storage; it does not calculate PageRank.

    ```
    <copy>
    %sql
    ALTER TABLE bank_accounts ADD (pagerank BINARY_DOUBLE);
    </copy>
    ```

21. **Expose PageRank as a graph property**

    Run the following paragraph to replace the definition of `BANK_GRAPH` using the same account vertices and transfer edges. `PROPERTIES ALL COLUMNS` exposes the table columns, including the new `PAGERANK` column, as graph properties.

    This changes the graph definition without deleting the underlying account or transfer rows. Adding a table column alone does not add it to the graph's earlier explicit property list. The newly exposed property remains null until we calculate and save the scores.

    ```
    <copy>
    %sql
    CREATE OR REPLACE PROPERTY GRAPH bank_graph
        VERTEX TABLES (
            bank_accounts
                KEY (id)
                LABEL bank_accounts
                PROPERTIES ALL COLUMNS
        )
        EDGE TABLES (
            bank_transfers
                KEY (txn_id)
                SOURCE KEY (src_acct_id)
                    REFERENCES bank_accounts (id)
                DESTINATION KEY (dst_acct_id)
                    REFERENCES bank_accounts (id)
                LABEL bank_transfers
                PROPERTIES ALL COLUMNS
        );
    </copy>
    ```

22. **Calculate and save PageRank**

    Run the following paragraph to calculate PageRank over the full `BANK_GRAPH`. The parameters set a maximum of **100 iterations**, a tolerance of **0.001**, a damping factor of **0.85**, and normalization to **FALSE**.

    `DBMS_OGA.PAGERANK` creates a temporary output property named `computed_pagerank`. Algorithm output exists only within this query. We use a different name from the graph's existing `PAGERANK` property to avoid a property-name conflict.

    `MERGE` matches each calculated score to its account ID and writes it into `BANK_ACCOUNTS.PAGERANK`. These saved scores are a snapshot: after changing accounts or transfers, rerun this calculation and the following commit paragraph to refresh them.

    ```
    <copy>
    %sql
    MERGE INTO bank_accounts target
    USING (
        SELECT acct_id, score
        FROM GRAPH_TABLE (
            DBMS_OGA.pagerank(
                bank_graph,
                PROPERTY(VERTEX OUTPUT computed_pagerank),
                100,
                0.001d,
                0.85d,
                FALSE
            )
            MATCH (a IS bank_accounts)
            COLUMNS (
                a.id AS acct_id,
                a.computed_pagerank AS score
            )
        )
    ) results
    ON (target.id = results.acct_id)
    WHEN MATCHED THEN
        UPDATE SET target.pagerank = results.score;
    </copy>
    ```

23. **Commit the saved scores**

    Run the following paragraph to commit the PageRank updates. This makes the saved values available to other database sessions, including a visualization session. The ranking and graph visualization paragraphs can then read the same committed scores.

    ```
    <copy>
    %sql
    COMMIT;
    </copy>
    ```

24. **Review the saved ranking**

    Run the following query to list account holders and their saved PageRank scores in descending order. Unlike the temporary algorithm output, these values are stored in `BANK_ACCOUNTS` and exposed through `BANK_GRAPH` for later queries and visualization.

    ```
    <copy>
    %sql
    SELECT id AS acct_id, name AS acct_holder, pagerank
    FROM bank_accounts
    ORDER BY pagerank DESC;
    </copy>
    ```

    ![Saved PageRank scores with Antonia first and Russell fourth](images/notebook-pagerank-saved-ranking.png)

25. With the workshop data, Antonia Mclachlan (account **387**) ranks first and Russell Rivera (account **934**) ranks fourth. These scores identify important positions in the transfer network and provide another lead for investigation.

    **Visualize PageRank around Antonia's account**

    Run the following SQL query to display the **3-hop payment chains starting at Antonia Mclachlan's account**. `ONE ROW PER STEP` returns each step along a matching chain. The vertex and edge IDs let Graph Studio retrieve the graph elements and their properties, including the saved `PAGERANK` values.

    Select **Graph visualization** for the result. This paragraph includes a saved vertex style: **PAGERANK > 0.007**, **size 20**, **red**. With the saved scores, only Antonia meets this threshold. The circles have a fixed highlighted size; they are not continuously scaled by PageRank.

    To highlight a broader group, open **Settings > Styles** (or **Highlights** in older interfaces), select uppercase `PAGERANK`, and lower the threshold, for example to `0.003`. To scale size or color continuously, create an interpolated style based on `PAGERANK`. SQL returns the graph data; the saved visualization settings control its appearance.

    If `PAGERANK` is missing from a vertex, rerun the graph-definition step and this visualization query. If its value is null, rerun the calculation and commit steps. The saved `0.007` threshold highlights Antonia only; lowering it to `0.003` highlights more accounts.

    ```
    <copy>
    %sql
    /* Adding a highlight to display a vertex differently based on its pagerank value helps you visually identify such nodes easily */
    SELECT * 
    FROM graph_table (BANK_GRAPH 
        MATCH (src) - []->{3} (dst) 
        WHERE src.name = 'ANTONIA MCLACHLAN'
        ONE ROW PER STEP ( v1, e1, v2 )
        COLUMNS (src.id AS acct_id, vertex_id(src) as src_id, vertex_id(v1) as v1_id, edge_id(e1) as e1_id, vertex_id(v2) as v2_id ) 
    )
    </copy>
    ```

    ![Three-hop SQL graph visualization with Antonia highlighted using saved PageRank](images/notebook-pagerank-three-hop.png)

    ![Saved vertex style using PAGERANK greater than 0.007 with red color and size 20](images/notebook-pagerank-style.png)

26. **Compare transfer patterns with DeepWalk**

    So far, we have used incoming transfers, circular payment chains, and PageRank to choose accounts for investigation. Suppose we know that accounts **934** and **387** are suspicious, but do not know which connection patterns to search for.

    DeepWalk learns vector representations of vertices from walks through the graph. We can use those representations to find accounts with similar graph contexts. Similarity provides leads for investigation; it does not classify an account as fraudulent.

    The following machine-learning paragraphs use `%python-pgx` and a graph loaded into PGX memory. The preceding PageRank calculation and visualization use `%sql` and the SQL property graph in the database.

    **Load the graph for machine learning**

    Run the following `%python-pgx` paragraph. It looks for `BANK_GRAPH` in the current PGX session and loads it from the database only if it is not already present. The resulting `graph` object is the input for DeepWalk.

    For the original workshop data, expect **1,000 vertices and 5,001 edges**. An existing in-memory graph is reused and is not refreshed by this code. If you changed the database graph after loading it, reload it in PGX before training so the model uses the intended data.

    ```
    <copy>
    %python-pgx
    GRAPH_NAME="BANK_GRAPH"
    # try getting the graph from the in-memory graph server
    graph = session.get_graph(GRAPH_NAME)
    # if it does not exist read it into memory
    if (graph == None) :
        session.read_graph_by_name(GRAPH_NAME, "pg_sql")
        print("Graph "+ GRAPH_NAME + " successfully loaded")
        graph = session.get_graph(GRAPH_NAME)
    else :
        print("Graph '"+ GRAPH_NAME + "' already loaded")
    </copy>
    ```

    ![BANK_GRAPH loaded into PGX for DeepWalk](images/load-graph.png)

27. **Configure the DeepWalk model**

    Run the following paragraph to create the model builder with a learning rate of **0.002**, **30 epochs**, and a random seed of **1**. This configures the model; the next training paragraph learns the vertex representations from `graph`.

    ```
    <copy>
    %python-pgx
    
    model = analyst.deepwalk_builder(
    learning_rate=0.002,
    num_epochs=30,
    seed=1,
    )
    </copy>
    ```

    ![Configure the DeepWalk model](images/deepwalk.png)

28. Now we will **train the DeepWalk model**. Run the following paragraph.


    ```
    <copy>
    %python-pgx
    
    import time
    start_ts = time.time()
    model.fit(graph)
    print("DeepWalk model training completed in {:.4f} seconds".format(time.time() - start_ts))
    </copy>
    ```

    ![Train the DeepWalk model](images/train-deepwalk.png)

29. Let's get the **most similar nodes to account 934** with respect to transfer patterns.


    ```
    <copy>
    %python-pgx
    similars_934 = model.compute_similars("BANK_ACCOUNTS(934)", 10)
    print("List of nodes most similar to node 934.")
    similars_934.print()
    </copy>
    ```

    ![Accounts similar to account 934 in the DeepWalk results](images/notebook-deepwalk-similar-934.png)

30. Now we will take look at **similar nodes to account 387** with respect to transfer patterns.


    ```
    <copy>
    %python-pgx
    similars_387 = model.compute_similars("BANK_ACCOUNTS(387)", 10)
    print("List of nodes most similar to node 387.")
    similars_387.print()
    </copy>
    ```

    ![Accounts similar to account 387 in the DeepWalk results](images/notebook-deepwalk-similar-387.png)

31. In the saved similarity results, account **135** appears near the top for both account **934** and account **387**. Excluding each account's match with itself, 135 is the closest match to 387; account 387 is the closest match to 934. Similarity rankings can change when the data or training run changes.

    The following SQL visualization shows outgoing **2-hop transfer chains from accounts 934, 387, and 135** so we can compare their surrounding connections. The notebook includes star styles for these three accounts. A star appears only when its rule matches a currently displayed vertex. Exit Exploration Mode and display the complete query result if a highlighted account is missing. Inspect a highlighted vertex to check its account ID.

    ```
    <copy>
    %sql
    /* 135 has a similar connection pattern to 934 and 387. Deepwalk helps you match such patterns in the graph. */
    SELECT * 
    FROM graph_table (BANK_GRAPH 
        MATCH (a)-[e1]->(m)-[e2]->(d) 
        WHERE a.id in (934, 387, 135)
        COLUMNS (vertex_id(a) as a_id, edge_id(e1) as e1_id, vertex_id(m) as m_id, edge_id(e2) as e2_id, vertex_id(d) as d_id ) 
    )
    </copy>
    ```

    ![Two-hop transfer graph with account highlight styles](images/notebook-deepwalk-two-hop-stars.png)

You have now completed this lab.

## Learn More

- [Oracle Property Graph](https://docs.oracle.com/en/database/oracle/property-graph/index.html)
- [Graph Developer's Guide for Property Graph - SQL DDL Statements for Property Graphs](https://docs.oracle.com/en/database/oracle/property-graph/26.4/spgdg/sql-ddl-statements-property-graphs.html)

## Acknowledgements

- **Author** - Kaylien Phan, Thea Lazarova, William Masdon
- **Contributors** - Melliyal Annamalai, Jayant Sharma, Ramu Murakami Gutierrez, Rahul Tasker, Renée Wikestad
- **Last Updated By/Date** - Denise Myrick, November 2026
