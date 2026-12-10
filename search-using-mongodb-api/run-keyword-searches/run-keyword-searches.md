# Prepare Search and Run a Keyword Query

## Introduction

The `MOVIES` collection is available through SQL and Oracle Database API for MongoDB. In this lab, generate embeddings for each movie summary. Create text and vector search indexes. Then verify that the text index returns movie titles.

Estimated Time: 15 minutes, plus embedding generation time

The examples use `ADMIN` in both the SQL worksheet and `mongosh`. This account is for demonstration purposes only. If you chose a dedicated user in Lab 1, continue with that account in both tools. `ADMIN` has the required privileges and can open Database Actions from the OCI Console. Applications should use a dedicated account with only the privileges they need.

### Objectives

In this lab, you will:

- Add a summary embedding to each movie document
- Create text and vector search indexes through the MongoDB API
- Run a keyword search against movie titles

### Prerequisites

- Lab 1 is complete and the `MOVIES` collection is available.
- Keep the SQL worksheet and connected `mongosh` session open.

## Task 1: Add summary embeddings

1. In the SQL worksheet, use the account from Lab 1 (`ADMIN` in the examples). Check the document count before generating embeddings:

    ```sql
    <copy>
    SELECT COUNT(*) AS movie_count
      FROM movies;
    </copy>
    ```

    Result:

    ```text
    MOVIE_COUNT
    -----------
           3800
    ```

    The workshop dataset contains **3,800 movie documents**. If your count is higher, stop and review the collection-loading step in Lab 1. You may have loaded the data more than once. If it is lower, check that the load completed before continuing.

2. Run the following statement. For every movie, the database reads the summary and runs the `MULTILINGUAL_E5_BASE` model. It stores the resulting vector as `summary_embedding` in the same JSON document.

    **Note:** Generating embeddings takes some time. Runtime depends on the embedding model, available database resources, and the number and length of the summaries. Keep the worksheet open and wait for the update and commit to finish. Do not run the update again while it is still executing.

    Parallel execution can help when the database service and resources support it. A `PARALLEL` hint can still result in serial execution rather than parallel DML. This example keeps the default settings. For tuning options, see [Autonomous AI Database service names and parallelism](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/predefined-database-services-names.html).

    ```sql
    <copy>
    UPDATE movies
       SET data = JSON_TRANSFORM(
         data,
         SET '$.summary_embedding' =
           TO_VECTOR(
             VECTOR_EMBEDDING(
               MULTILINGUAL_E5_BASE
               USING JSON_VALUE(
                 data,
                 '$.summary'
                 RETURNING VARCHAR2(32767)
                 NULL ON ERROR
               ) AS data
             )
           )
       );

    COMMIT;
    </copy>
    ```

3. After the update completes, confirm that all documents contain the new field:

    ```sql
    <copy>
    SELECT COUNT(*) AS embedded_movies
      FROM movies
     WHERE JSON_EXISTS(data, '$.summary_embedding');
    </copy>
    ```

    Result:

    ```text
    EMBEDDED_MOVIES
    --------------
              3800
    ```

    `EMBEDDED_MOVIES` should match the original count of **3,800**. The update adds a field to each document; it does not add more movies.

4. Return to `mongosh` using the same account (`ADMIN` in the examples). Inspect one updated document:

    ```javascript
    <copy>
    db.MOVIES.findOne(
      {},
      { _id: 0, title: 1, year: 1, summary_embedding: 1 }
    );
    </copy>
    ```

    Look for the movie title, year, and `summary_embedding` field. Some clients display the vector as BSON `Binary` data rather than a readable list of numbers. That is its encoded representation, not an error. SQL updated the document, and the MongoDB API reads the same change without copying the data.

## Task 2: Create the search indexes

1. Keep using the `mongosh` session and schema from Lab 1. The examples use `ADMIN`.

2. Create the text search index for movie titles:

    ```javascript
    <copy>
    db.MOVIES.createSearchIndex(
      "title_idx",
      { mappings: { dynamic: true } }
    );
    </copy>
    ```

    If text index creation fails with a preview-related error, ask your database administrator to check the ORDS setting. The examples use `ADMIN`:

    ```sql
    <copy>
    SELECT key, value
      FROM user_ords_properties
     WHERE key = 'mongo.preview';
    </copy>
    ```

    The value must be lowercase `true`. If the row is missing or has another value, ask your Autonomous AI Database administrator to follow Get Started. The administrator must enable and commit the setting. Disconnect and reconnect `mongosh` afterward. Continue with your original workshop account after the check. The setting can take up to 15 minutes to apply across the database. See [MongoDB API preview configuration](https://docs.oracle.com/en/database/oracle/mongodb-api/mgapi/support-mongodb-apis-operations-and-data-types-reference.html).

3. Create a vector search index for the 768-dimension summary embeddings. Use cosine similarity. If you loaded another model, set `numDimensions` to its dimension count.

    ```javascript
    <copy>
    db.MOVIES.createSearchIndex(
      "summary_vec_idx",
      "vectorSearch",
      {
        fields: [
          {
            type: "vector",
            path: "summary_embedding",
            numDimensions: 768,
            similarity: "cosine"
          }
        ]
      }
    );
    </copy>
    ```

4. Retrieve the search indexes and confirm that `title_idx` and `summary_vec_idx` are present:

    ```javascript
    <copy>
    db.MOVIES.getSearchIndexes()
    </copy>
    ```

    Both indexes should show `status: 'READY'` and `queryable: true` before you continue:

    Result:

    ```javascript
    [
      {
        fullName: '$ora:MOVIES.title_idx',
        name: 'title_idx',
        status: 'READY',
        queryable: true
      },
      {
        fullName: '$ora:MOVIES.summary_vec_idx',
        name: 'summary_vec_idx',
        status: 'READY',
        queryable: true
      }
    ]
    ```

    ![Captured mongosh output lists title_idx and summary_vec_idx on MOVIES, both with READY status and queryable set to true.](images/verify-search-indexes.jpg)

## Task 3: Run a keyword search

1. Run a `$search` aggregation against the `title` field:

    ```javascript
    <copy>
    db.MOVIES.aggregate([
      {
        $search: {
          text: {
            path: "title",
            query: "avengers"
          }
        }
      },
      {
        $project: {
          _id: 0,
          title: 1,
          year: 1
        }
      }
    ]);
    </copy>
    ```

    Result:

    ```javascript
    [
      { title: 'Avengers: Age of Ultron', year: 2015 },
      { title: 'Avengers: Infinity War', year: 2018 },
      { title: 'Avengers: Endgame', year: 2019 },
      { title: 'The Avengers', year: 2012 }
    ]
    ```

2. Confirm that the aggregation returns movie titles and years.

3. Run the complete aggregation below. It searches for `avengers captain` and adds `matchCriteria: "any"`. Titles that match either term can appear in the results:

    ```javascript
    <copy>
    db.MOVIES.aggregate([
      {
        $search: {
          text: {
            path: "title",
            query: "avengers captain",
            matchCriteria: "any"
          }
        }
      },
      {
        $project: {
          _id: 0,
          title: 1,
          year: 1
        }
      }
    ]);
    </copy>
    ```

    Result:

    ```javascript
    [
      { title: 'Captain Marvel', year: 2019 },
      { title: 'Captain America: The Winter Soldier', year: 2014 },
      { title: 'Captain Mike Across America', year: 2007 },
      { title: 'Captain America: Civil War', year: 2016 },
      { title: 'Avengers: Age of Ultron', year: 2015 },
      { title: 'Avengers: Infinity War', year: 2018 },
      { title: 'Avengers: Endgame', year: 2019 },
      { title: 'The Avengers', year: 2012 }
    ]
    ```

4. Keep the SQL worksheet and `mongosh` session open for the semantic searches in Lab 3.

You are ready to proceed to Lab 3 and search movie summaries by meaning.

## Learn More

- [MongoDB API Feature Support](https://docs.oracle.com/en/database/oracle/mongodb-api/mgapi/support-mongodb-apis-operations-and-data-types-reference.html)
- [Aggregation Pipelines](https://docs.oracle.com/en/database/oracle/mongodb-api/mgapi/pipelines.html)
- [Keyword Search Examples with Oracle Database API for MongoDB](https://blogs.oracle.com/autonomous-ai-database/search-examples-using-oracle-ai-database-api-for-mongodb)

## Acknowledgements

- **Author** - Gael Palomino
- **Last Updated By/Date** - Gael Palomino, December 2026
- **Source** - [Search Examples using Oracle AI Database API for MongoDB](https://blogs.oracle.com/autonomous-ai-database/search-examples-using-oracle-ai-database-api-for-mongodb)
