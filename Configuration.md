This document describes the configuration options for the CivicSage backend application. The application is
configured via environment variables. These environment variables are backed by Springs configuration properties. The following
sections describe the different configuration options.

## Database

The application requires a SQL database to store metadata, chat history and vector store data. It has been tested with
MariaDB. PostgreSQL support is included, but not tested. The database connection is configured via the following
environment variables.

| Environment Variable         | Default Value | Example Values                          | Description                              | Possible Values    | Required |
|------------------------------|---------------|-----------------------------------------|------------------------------------------|--------------------|----------|
| `SPRING_DATASOURCE_URL`      | `null`        | `jdbc:mariadb://localhost:3306/example` | The JDBC URL of the database.            | any valid JDBC URL | Yes      |
| `SPRING_DATASOURCE_USERNAME` | `null`        | `example`                               | The username to connect to the database. | any valid username | Yes      |
| `SPRING_DATASOURCE_PASSWORD` | `null`        | `example`                               | The password to connect to the database. | any valid password | Yes      |

## Security

You can set allowed CORS origins via the following environment variable.

| Environment Variable                 | Default Value | Description                                                                   | Possible Values              | Required |
|--------------------------------------|---------------|-------------------------------------------------------------------------------|------------------------------|----------|
| `CIVICSAGE_SECURITY_ALLOWED-ORIGINS` | `*`           | A comma separated list of allowed CORS origins. Use `*` to allow all origins. | any valid CORS origin or `*` | Yes      |

## Object Storage

The application requires an object storage to store files. It has been tested with Garage. However, any S3
compatible storage should work. The object storage connection is configured via the following environment variables.

| Environment Variable       | Default Value      | Description                                                                                    | Possible Values       | Required |
|----------------------------|--------------------|------------------------------------------------------------------------------------------------|-----------------------|----------|
| `CIVICSAGE_S3_URL`         | `null`             | The URL of the S3 compatible object storage.                                                   | any valid URL         | Yes      |
| `CIVICSAGE_S3_ACCESS-KEY`  | `null`             | The access key to connect to the object storage.                                               | any valid access key  | Yes      |
| `CIVICSAGE_S3_SECRET-KEY`  | `null`             | The secret key to connect to the object storage.                                               | any valid secret key  | Yes      |
| `CIVICSAGE_S3_REGION`      | `garage`           | The region of the bucket. This is required by some object storage providers.                   | any valid region      | No       |
| `CIVICSAGE_S3_BUCKET_NAME` | `civicsage-bucket` | The name of the bucket to use in the object storage. If it does not exist, it will be created. | any valid bucket name | No       |

## Embedding Model

Prior versions did host the embedding model within this application. For better scaling the LLM has been separated into
a separate source. Setting up the model is not scope of this project. For development, we recommend the usage of Docker
Model Runner. For production, a separate service should be used, self-hosted or from a cloud provider. Configuring the
model is done using the following environment variables.

| Environment Variable                          | Default Value                    | Description                                                                                          | Possible Values      | Required |
|-----------------------------------------------|----------------------------------|------------------------------------------------------------------------------------------------------|----------------------|----------|
| `SPRING_AI_OPENAI_BASE_URL`                   | `http://localhost:12434/engines` | A URL pointing to an OpenAI compatible API hosting an embedding model.                               | any valid URL        | Yes      |
| `SPRING_AI_OPENAI_API_KEY`                    | `test`                           | The authentication key for the API.                                                                  | Any string           | Yes      |
| `SPRING_AI_OPENAI_EMBEDDING_OPTIONS_MODEL`    | `ai/mxbai-embed-large`           | The name of the model to use for embeddings.                                                         | any string           | Yes      |
| `CIVICSAGE_EMBEDDING_MODEL_CONTEXT_LENGTH`    | `256`                            | The context length of the embedding model in tokens.                                                 | any positive integer | Yes      |
| `CIVICSAGE_EMBEDDING_DOCUMENT_CONTEXT_LENGTH` | `256`                            | The maximum length of documents to embed. Must be less than or equal to context length of the model. | any positive integer | No       |

## Vector Store

You can switch between different vector stores.
The default is the MariaDB VectorStore, which is configured via the following environment variables.

| Environment Variable                                          | Default Value   | Description                                                                                                             | Possible Values                                  | Required |
|---------------------------------------------------------------|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|----------|
| `CIVICSAGE_AI_VECTORSTORE_TYPE`                               | `mariadb`       | The type of database to store vectors in. (1)                                                                           | `mariadb`, `postgresql`                          | No       |
| `CIVICSAGE_AI_VECTORSTORE_INITIALIZE-SCHEMA`                  | `true`          | Weather to initialize the database schema on startup.                                                                   | `true`, `false`                                  | No       |
| `CIVICSAGE_AI_VECTORSTORE_REMOVE-EXISTING-VECTORSTORE-TABLE` | `false`         | Whether to remove the existing vector store table if it exists.                                                         | `true`, `false`                                  | No       |
| `CIVICSAGE_AI_VECTORSTORE_SCHEMA-NAME`                        | `null`          | The name of the schema to use for the vector store.                                                                     | any string or `null` for default from datasource | No       |
| `CIVICSAGE_AI_VECTORSTORE_SCHEMA-VALIDATION`                  | `false`         | Enables schema and table name validation to ensure they are valid and existing objects.                                 | `true`, `false`                                  | No       |
| `CIVICSAGE_AI_VECTORSTORE_TABLE-NAME-PREFIX`                  | `vector_store_` | The prefix for the table names in the vector store. This is used to create a unique table name based on the model name. | any string                                       | No       |
| `CIVICSAGE_AI_VECTORSTORE_DISTANCE`                           | `cosine`        | The distance metric to use for the vector store. MariaDB only supports `cosine` and `euclidean`.                        | `cosine`, `euclidean`, `negative_inner_product`  | No       |

1.We are currently not testing the PostgreSQL vector store, so it may not work as expected.
Spring AI does not support vectors with more than 2000 dimensions with PostgreSQL, thus we decided to use MariaDB.

## Chat Model

The chat model can be configured via the following environment variables.

| Environment Variable                   | Default Value                                                                                                                                            | Description                                                                    | Possible Values      | Required |
|----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|----------------------|----------|
| `SPRING_AI_OPENAI_CHAT_BASEURL`        | `http://localhost:12434/engines`                                                                                                                         | A URL pointing to an OpenAI compatible API hosting a chat model.               | any valid URL        | Yes      |
| `SPRING_AI_OPENAI_CHAT_APIKEY`         | `test`                                                                                                                                                   | The authentication key for the API.                                            | any string           | Yes      |
| `SPRING_AI_OPENAI_CHAT_OPTIONS_MODEL`  | `ai/smollm2`                                                                                                                                             | The name of the model to use for chat interactions.                            | any string           | Yes      |
| `CIVICSAGE_CHAT_MODEL_CONTEXT-LENGTH`  | `8000`                                                                                                                                                   | The context length of the chat model in tokens.                                | any positive integer | Yes      |
| `CIVICSAGE_CHAT_DEFAULT-SYSTEM-PROMPT` | see [`AIProperties`](https://github.com/uol-esis/CivicSage-Backend/blob/dev/src/main/java/de/uol/pgdoener/civicsage/autoconfigure/AIProperties.java#L22) | The default system prompt                                                      | any string           | No       |
| `CIVICSAGE_CHAT_CHAT-LIFETIME`         | 4 days                                                                                                                                                   | The time after which a chat is deleted if it does not have any interactions.   | any duration         | No       |
| `CIVICSAGE_CHAT_UNUSED-FILE-LIFETIME`  | 1 hour                                                                                                                                                   | The time after which a file is deleted if it is not used in a chat or indexed. | any duration         | No       |

## Upload Limits

Upload limits can be configured via the following environment variables.

| Environment Variable                        | Default Value | Possible Values                 | Required |
|---------------------------------------------|---------------|---------------------------------|----------|
| `SPRING_SERVLET_MULTIPART_MAX_FILE_SIZE`    | `10MB`        | any valid size (e.g. 5MB, 20MB) | No       |
| `SPRING_SERVLET_MULTIPART_MAX_REQUEST_SIZE` | `10MB`        | any valid size (e.g. 5MB, 20MB) | No       |
| `SERVER_TOMCAT_MAX_PART_COUNT`              | `10`          | any integer                     | No       |
| `SERVER_TOMCAT_MAX_PART_HEADER_SIZE`        | `512B`        | any valid size (e.g. 256B, 1KB) | No       |

## Bootstrap-Indexing

You can provide a directory containing files to be indexed on startup. This is configured via the following
environment variable.

| Environment Variable                 | Default Value | Description                                                                                 | Possible Values | Required |
|--------------------------------------|---------------|---------------------------------------------------------------------------------------------|-----------------|----------|
| `CIVICSAGE_BOOTSTRAP_DATA_DIRECTORY` | `null`        | A path to a directory containing files to index. If it is `null`, no files will be indexed. | any valid path  | No       |

## Caching

The application uses caching to improve search performance. Caching can be configured via the following environment
variables.

| Environment Variable         | Default Value                           | Description                       | Possible Values | Required |
|------------------------------|-----------------------------------------|-----------------------------------|-----------------|----------|
| `SPRING_CACHE_CAFFEINE_SPEC` | `maximumSize=50,expireAfterAccess=600s` | The Caffeine cache specification. | any valid spec  | No       |

## Logging

> [!WARNING]
> Be cautious when setting the logging level to `DEBUG` or `TRACE` in a production environment, as this may lead to
> performance degradation and potentially expose sensitive information in the logs.

The logging level can be configured via the following environment variables.

| Environment Variable                      | Default Value | Description                                                    | Possible Values                           | Required |
|-------------------------------------------|---------------|----------------------------------------------------------------|-------------------------------------------|----------|
| `LOGGING_LEVEL_ROOT`                      | `INFO`        | The logging level for the root logger.                         | `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` | No       |
| `LOGGING_LEVEL_DE_UOL_PGDOENER_CIVICSAGE` | `INFO`        | The logging level for the `de.uol.pgdoener.civicsage` package. | `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` | No       |
