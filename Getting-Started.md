## Development Environment

You need the following:

* Java 21 or newer
* Docker

In order to use the application you need to provide a configuration to access a LLM. Our recommended approach during
development is to use [Docker Model Runner](https://docs.docker.com/ai/model-runner/) (DMR). But you may also provide
the configuration for openAI or any other platform that provides a openAI like API. The default models to use are
currently `ai/mxbai-embed-large` for embeddings and `ai/smollm2` for the chat. Please provide it via
`docker model pull ai/mxbai-embed-large` and `docker model pull ai/smollm2`.

Additionally, you need to provide a database and object storage. Refer to the [../blob/dev/docker/README.md](docker/README.md)
for more information on how to set up the required services using Docker Compose.

Once the database and object storage are running and you have created a `application-dev.yaml` you can start the application.
