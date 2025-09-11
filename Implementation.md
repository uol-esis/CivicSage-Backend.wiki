This page describes how the backend implements the API and the internal processes.

## Basic Structure

The backend can be divided into nine parts.

1. Uploading and downloading files
2. Indexing files and websites as well as listing, deleting and updating sources
3. Bootstrap-Indexing
4. Reindexing with new embedding model
5. Searching in indexed sources
6. Chat interactions
7. Periodic cleanup of files and chats
8. A system endpoint providing basic information about the server and connected models
9. Feedback

The API implemented by this backend is defined in an OpenAPI document in
[uol-esis/CivicSage-OpenAPI](https://github.com/uol-esis/CivicSage-OpenAPI). If the backend is running, you can find a
Swagger UI at `https://example.com/swagger-ui/index.html`.

To make the implementation easier, the backend is using the `openapi-generator-maven-plugin` with the `spring` generator
to generate models, controllers and a springdoc configuration.

## Uploading and Downloading Files

Files are handled by the `/files` endpoint, which is implemented by the
[`FilesController`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/api/controller/FilesController.java). When a
file is uploaded, it is stored in the object storage. The metadata of the file is stored in the database. The database
table is modeled by the
[`FileSource`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/business/source/FileSource.java) class.
Notably, each file has a unique `fileId` which is used to identify the file. This id can be used to reference the file
in other endpoints, e.g. when indexing the file.

### File States

Operations on files can have different effects, based on the state of the file. In this context the relevant states are
defined by the attributes `boolean temporary` and `Set<UUID> usedByChats`. A file where temporary is `false` is referred
to as a permanent file. A permanent file is embedded, shows up in searches and in the list of sources. A temporary file
is not embedded and does not show up in any lists. It is only used by chats as additional context provided in a user
message.

![Files](https://github.com/user-attachments/assets/732597f4-ae0b-4f10-884e-98e8df9a282a)


## Indexing, Listing, Deleting and Updating Sources

## Searching in Indexed Sources

## Chat Interactions

## Bootstrap-Indexing

## Cleanup

## System Endpoint

## Feedback

