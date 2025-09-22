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
currently `ai/mxbai-embed-large` for embeddings and `ai/smollm2` for the chat. Please provide it via
`docker model pull ai/mxbai-embed-large` and `docker model pull ai/smollm2`.

Additionally, you need to provide a database and object storage. Refer to the
[docker/README.md](../blob/dev/docker/README.md) for more information on how to set up the required services using
Docker Compose.

Once the database and object storage are running, and you have created a `application-dev.yaml` you can start the
application.

You may update the `civicsage.bootstrap.data.directory` property in `application-dev.yaml` to point to a directory
containing files you want to be indexed on startup.

## How to Deploy

### Docker (Recommended)

* Requirements for the Server this should run on (Docker, ...?)
* Where do I get the image from?
* Which ports do I need to open?
* Configuration (see configuration wiki page, you don't have to repeat everything, just point out the required parts)
    * Database
        * Which docker image?
        * Configuration for this container (e.g. environment variables)
        * Which ports to open?
        * What volumes to mount?
    * Object Storage
        * Which docker image?
        * Configuration for this container (e.g. environment variables and initial setup with: How to create a bucket?
          and get access to it?)
        * Which ports to open?
        * What volumes to mount?
    * LLM Access
    * Security
    * Logging. (When is data from sources or chats logged? I actually don't know this myself. I have to check all log
      calls.)
* How can I also deploy the frontend?
    * Maybe just point to a frontend wiki page?
* Example `docker-compose.yaml` file. This is already in the `docker` folder. Check if it is up to date and complete.
