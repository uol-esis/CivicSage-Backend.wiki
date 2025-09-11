This page describes how the backend implements the API and the internal processes.

## Basic Structure

The backend can be divided into eight parts.

1. Uploading and downloading files
2. Indexing files and websites as well as listing, deleting and updating sources
3. Searching in indexed sources
4. Chat interactions
5. Bootstrap-Indexing
6. Periodic cleanup of files and chats
7. A system endpoint providing basic information about the server and connected models
8. Feedback

The API implemented by this backend is defined in an OpenAPI document in [uol-esis/CivicSage-OpenAPI](https://github.com/uol-esis/CivicSage-OpenAPI). If the 
backend is running, you can find a Swagger UI at `https://example.com/swagger-ui/index.html`.

To make the implementation easier, the backend is using the `openapi-generator-maven-plugin` with the `spring` generator
to generate models, controllers and a springdoc configuration.

## Uploading and Downloading Files

Files are handled by the `/files` endpoint, which is implemented by the 
[`FilesController`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/api/controller/FilesController.java).

### Upload

[FileSource](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/business/source/FileSource.java)
