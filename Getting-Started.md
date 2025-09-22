# Getting Started

This document will help you to get started with the CivicSage application. It covers both setting up a development
environment and how to deploy the application.

## Development Environment

You need the following:

* Java 21 or newer
* Docker
* Docker Compose (recommended)

We recommend using IntelliJ IDEA. Refer to the readme, if you have compilation errors in the IDE.

In order to use the application you need to provide a configuration to access a LLM. Our recommended approach during
development is to use [Docker Model Runner](https://docs.docker.com/ai/model-runner/) (DMR). But you may also provide
the configuration for openAI or any other platform that provides a openAI like API. The default models to use are
currently `ai/mxbai-embed-large` for embeddings and `ai/smollm2` for the chat. Please provide them via
`docker model pull ai/mxbai-embed-large` and `docker model pull ai/smollm2`.

Additionally, you need to provide a database and object storage. Refer to the
[docker/README.md](../blob/dev/docker/README.md) for more information on how to set up the required services using
Docker Compose.

Once the database and object storage are running, and you have created a `application-dev.yaml` you can start the
application.

You may update the `civicsage.bootstrap.data.directory` property in `application-dev.yaml` to point to a directory
containing files you want to be indexed on startup.

## How to Deploy

CivicSage can be deployed in various ways. Most prominently using Docker, but it can also be deployed directly as a Java application.

> [!NOTE]
> This repository only contains the backend. For a frontend implementation please check out the [CivicSage-Frontend](https://github.com/uol-esis/CivicSage-Frontend).


### Independent Prerequisites

CivicSage relies on external services to be accessible. These may or may not be hosted on the same server as CivicSage.
The required services are (bold ones are recommended and tested):
- A database (which also acts as a *VectorStore*) (e.g. **MariaDB**, PostgreSQL, ...)
- An object storage (e.g. **Garage**, MinIO, Amazon S3, ...)
- A LLM provider (e.g. **Ollama**, **Docker Model Runner**, OpenAI, Azure OpenAI, ...)


You may set these up using Docker or whatever suits your needs. Please refer to the documentation of the respective services. For example `docker-compose.yaml` files for these services, please scroll down to the end of this page.

It is recommended, though not required, to configure these services with the default values defined by CivicSage, so that the example `docker-compose.yaml` file for CivicSage works pretty much out of the box. Notably, this means:

- Database name is `civicsage`
- S3 Bucket name is `civicsage-bucket`

Depending on your choice of services, steps may vary for creating the database, bucket and S3 access credentials. Please refer to the documentation of the respective services. Tables within the database will be created automatically by CivicSage on first startup and should not be created by hand.



### Docker (Recommended)

CivicSage can be deployed using Docker, which simplifies the setup process and ensures consistency across environments.

Provided you have the prerequisites set up and Docker together with Docker compose installed, you can use the following `docker-compose.yaml` file to deploy CivicSage and its dependencies.

```yaml
name: CivicSage Stack
services:
  civicsage:
    image: ghcr.io/uol-esis/civicsage-backend:dev
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mariadb://db.example.com/civicsage
      SPRING_DATASOURCE_USERNAME: dbuser
      SPRING_DATASOURCE_PASSWORD: <strongpassword>
      CIVICSAGE_SECURITY_ALLOWEDORIGINS: "*"
      SPRING_AI_OPENAI_EMBEDDING_BASEURL: api.llmprovider.com
      SPRING_AI_OPENAI_EMBEDDING_APIKEY: <yourapikey>
      SPRING_AI_OPENAI_CHAT_BASEURL: api.llmprovider.com
      SPRING_AI_OPENAI_CHAT_APIKEY: <yourapikey>
      CIVICSAGE_S3_URL: https://s3.example.com
      CIVICSAGE_S3_ACCESS-KEY: <youraccesskey>
      CIVICSAGE_S3_SECRET-KEY: <yoursecretkey>
    # Uncomment and adjust the following line if you want to index files on startup
    # volumes:
    # - /path/to/files:/data
```

Please update your configuration values accordingly. For further options on how to configure CivicSage, please refer to the [[Configuration]].

Please notice the tag `dev` in the image name. You may want to change this to a specific version once you are ready to deploy a stable version. `dev` is automatically built from the `dev` branch after each push and may contain unstable or experimental features.


### Build from Source

There are no precompiled binaries available to deploy the server. You need to build the application from source. In order to do so, you need to have Java 21 or newer installed. Clone the repository and run:

```bash
./mvnw clean package -DskipTests
```

This will create a `target` directory containing a `civicsage-backend-<version>.jar` file. You can run this file using:

```bash
java -jar target/civicsage-backend-<version>.jar
```

In order to configure the application, you may use environment variables as shown in the Docker section above or create an `application.yaml` file in the same directory as the jar file. Please refer to the [[Configuration]] page for more details on configuration options.

Please have a look into the following guide on how to deploy or install this jar file as a service on your system: [https://docs.spring.io/spring-boot/how-to/deployment/installing.html](https://docs.spring.io/spring-boot/how-to/deployment/installing.html)

### Example Docker Compose Files for Prerequisites

Here are some example `docker-compose.yaml` files for setting up the required services. Please adjust them to your needs. 

These are minimal examples and may need additional configuration for production use. Please refer to the official documentation of each service for more details.

#### MariaDB

[https://mariadb.com/docs](https://mariadb.com/docs)

```yaml
name: MariaDB
services:
  db:
    image: mariadb:11.8.2-ubi9
    ports:
      - "3306:3306"
    environment:
      - MARIADB_USER=example
      - MARIADB_PASSWORD=example
      - MARIADB_DATABASE=example
      - MARIADB_ROOT_PASSWORD=example
    healthcheck:
      test: [ "CMD", "healthcheck.sh", "--connect", "--innodb_initialized" ]
      start_period: 10s
      interval: 10s
      timeout: 5s
      retries: 3
    volumes:
      - civicsage-db-data:/var/lib/mysql    

volumes:
  civicsage-db-data:
```

#### Garage

[https://garagehq.deuxfleurs.fr/documentation/quick-start/](https://garagehq.deuxfleurs.fr/documentation/quick-start/)

```yaml
name: Garage
services:
  garage:
    image: dxflrs/garage:v2.0.0
    container_name: garaged
    ports:
      - "3900:3900"
      - "3901:3901"
    volumes:
    # Please provide your own configuration file here
      - /path/to/garage.toml:/etc/garage.toml
      - garage-meta:/var/lib/garage/meta
      - garage-data:/var/lib/garage/data
volumes:
  garage-meta:
  garage-data:
```

#### Ollama

[https://docs.ollama.com/](https://docs.ollama.com/)

> [!NOTE]
> For better performance, you might want to assign a GPU to the container. Please refer to the Ollama documentation for details.

```yaml
name: Ollama
services:
  ollama:
    volumes:
    - ollama:/root/.ollama
    ports:
    - 11434:11434
    container_name: ollama
    image: ollama/ollama
volumes:
  ollama:
```
