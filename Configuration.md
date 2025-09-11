## Configuring the EmbeddingModel

Prior versions did host the embedding model within this application. For better scaling the LLM has been separated into
a separate source. Setting up the model is not scope of this project. For development, we recommend the usage of Docker
Model Runner. For production, a separate service should be used, self-hosted or from a cloud provider. Configuring the
model is done using the following properties:

```properties
spring.ai.openai.base-url=http://localhost:12434/engines
spring.ai.openai.api-key=test
spring.ai.openai.embedding.options.model=ai/mxbai-embed-large
```

or environment variables

```

```

## Configuring the VectorStore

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

You can also use the `PostgreSQL VectorStore by setting the type to `postgresql`:

```properties
civicsage.ai.vectorstore.type=postgresql
```

However, we are not currently testing this vector store, so it may not work as expected.
Spring AI does not support vectors with more than 2000 dimensions with PostgreSQL, thus we decided to use MariaDB.

## Upload limits

Upload limits can be configured via the following properties. The default values are:

```properties
spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=10MB
server.tomcat.max-part-count=10
server.tomcat.max-part-header-size=512B
```
