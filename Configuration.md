## Embedding Model

Prior versions did host the embedding model within this application. For better scaling the LLM has been separated into
a separate source. Setting up the model is not scope of this project. For development, we recommend the usage of Docker
Model Runner. For production, a separate service should be used, self-hosted or from a cloud provider. Configuring the
model is done using the following properties:

```properties
spring.ai.openai.base-url=http://localhost:12434/engines
spring.ai.openai.api-key=test
spring.ai.openai.embedding.options.model=ai/mxbai-embed-large
civicsage.embedding.model.context-length=256
```

or environment variables

```bash
SPRING_AI_OPENAI_BASE_URL=http://localhost:12434/engines
SPRING_AI_OPENAI_API_KEY=test
SPRING_AI_OPENAI_EMBEDDING_OPTIONS_MODEL=ai/mxbai-embed-large
CIVICSAGE_EMBEDDING_MODEL_CONTEXT_LENGTH=256
```

## Vector Store

You can switch between different vector stores.
The default is the MariaDB VectorStore, which is configured via the following properties:

```properties
civicsage.ai.vectorstore.type=mariadb
civicsage.ai.vectorstore.initialize-schema=false
civicsage.ai.vectorstore.remove-existing-vector-store-table=false
civicsage.ai.vectorstore.schema-name=null
civicsage.ai.vectorstore.schema-validation=false
civicsage.ai.vectorstore.table-name-prefix=vector_store_
civicsage.ai.vectorstore.distance=cosine
```

or environment variables

```bash
CIVICSAGE_AI_VECTORSTORE_TYPE=mariadb
CIVICSAGE_AI_VECTORSTORE_INITIALIZE_SCHEMA=false
CIVICSAGE_AI_VECTORSTORE_REMOVE_EXISTING_VECTOR_STORE_TABLE=false
CIVICSAGE_AI_VECTORSTORE_SCHEMA_NAME=null
CIVICSAGE_AI_VECTORSTORE_SCHEMA_VALIDATION=false
CIVICSAGE_AI_VECTORSTORE_TABLE_NAME_PREFIX=vector_store_
CIVICSAGE_AI_VECTORSTORE_DISTANCE=cosine
```

You can also use the PostgreSQL VectorStore by setting the type to `postgresql`:

```properties
civicsage.ai.vectorstore.type=postgresql
```

However, we are not currently testing this vector store, so it may not work as expected.
Spring AI does not support vectors with more than 2000 dimensions with PostgreSQL, thus we decided to use MariaDB.

## Chat Model

The chat model can be configured via the following properties. The default values are:

```properties
spring.ai.openai.chat.options.model=ai/smollm2
spring.ai.openai.chat.base-url=http://localhost:12434/engines
spring.ai.openai.chat.api-key=test
civicsage.chat.model.context-length=8000
```

or environment variables

```bash
SPRING_AI_OPENAI_CHAT_OPTIONS_MODEL=ai/smollm2
SPRING_AI_OPENAI_CHAT_BASEURL=http://localhost:12434/engines
SPRING_AI_OPENAI_CHAT_APIKEY=test
CIVICSAGE_CHAT_MODEL_CONTEXT_LENGTH=8000
```

## Upload Limits

Upload limits can be configured via the following properties. The default values are:

```properties
spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=10MB
server.tomcat.max-part-count=10
server.tomcat.max-part-header-size=512B
```

or environment variables

```bash
SPRING_SERVLET_MULTIPART_MAX_FILE_SIZE=10MB
SPRING_SERVLET_MULTIPART_MAX_REQUEST_SIZE=10MB
SERVER_TOMCAT_MAX_PART_COUNT=10
SERVER_TOMCAT_MAX_PART_HEADER_SIZE=512B
```
