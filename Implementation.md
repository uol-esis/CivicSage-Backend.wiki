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

The following simplified diagram shows the possible states of a file and the transitions between them assuming there is
only one chat using the file. The transitions are triggered by API calls. All calls reference the same file.

![Files state diagram](https://github.com/user-attachments/assets/c812307f-25b7-47c8-b8cf-04035896f04e)

If a file is uploaded, it is either temporary or not.

If it is temporary, it is initially in the state
`Temporary, Unsed`. In this state, it is not embedded and not used by any chat. This state is usually only used for a
short time until the file is used in a chat. If no chat uses the file for a certain time, it is deleted in the cleanup
process (see [Cleanup](#Cleanup)).

If a chat uses the file, it transitions to the state `Temporary, Used by Chats`. In this state, it is still not
embedded, but used by a chat. If the chat is deleted, the file is deleted as well. If the file was used by other
chats, it is not deleted.

If the file is uploaded again, but with `temporary` set to `false`, it transitions to the state `Permanent, Used by
Chats`. In this state, it is embedded and used by a chat. If the chat is deleted, the file remains in the state
`Permanent, Not Used by Chats`. This is also the default state for files that are uploaded with `temporary` set to
`false`. In this state, the file is embedded and not used by any chat.

If a file is in the state `Permanent, Not Used by Chats` and a chat uses the file, it transitions to the state
`Permanent, Used by Chats`. If the file is deleted, it transitions to the state `Temporary, Used by Chats`.

These states define the lifecycle of a file.

### Collisions

Files are hashed using SHA-256 when they are uploaded.

If a file is uploaded as temporary and a permanent file with the same hash already exists, the collision is ignored and
the id of the existing file is returned. The file is not saved again in the object storage and the database. The
existing file remains permanent.

If a file is uploaded as permanent and a temporary file with the same hash already exists, the temporary file is
upgraded to a permanent file. The id of the existing file is returned. The file is not saved again in the object storage
and the database.

If a file is uploaded as permanent and a permanent file with the same hash already exists, the collision is not ignored.
An error is returned and the file is not saved again in the object storage and the database.

If a file is uploaded as temporary and a temporary file with the same hash already exists, the collision is ignored and
the id of the existing file is returned. The file is not saved again in the object storage and the database. The
existing file remains temporary.

## VectorStore

To provide search results, the backend uses a vector store to handle embeddings and similarity search.
The vector store and embedding model can be configured as described in the Configuration wiki page.
By default, the vector store is implemented using MariaDB, but PostgreSQL can also be used, although it is not
actively tested.

Since the Spring AI VectorStore does not provide all methods needed our implementation, we created a
[
`VectorStoreExtension`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/business/embedding/VectorStoreExtension.java)
interface, which has an implementation for each supported vector store.

If you want to use a new vector store, you need to implement this interface for the new vector store.
Furthermore, you need to update the
[`AIProperties`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/autoconfigure/AIProperties.java) and the
[`VectorStoreConfig`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/config/VectorStoreConfig.java).

## Indexing, Listing, Deleting and Updating Sources

Sources are handled by the `/index/file`, `/index/website` and `/sources` endpoints, which are implemented by the
[`IndexController`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/api/controller/IndexController.java) and
[`SourcesController`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/api/controller/SourcesController.java).

In this project, the term `indexing` refers to the process of embedding a source and adding the embeddings to the vector
store.

### Indexing new Sources

Indexing of sources can be split in two parts. Reading the source and embedding it. One the source has been read, it is
put into the `EmbeddingBacklog` to be embedded and added to the vector store. This is an asynchronous process.
Thus, the indexing process returns immediately after adding the source to the backlog. The actual embedding and adding
to the vector store is done in the background.

#### Files

To index a file, first upload it via the `/files` endpoint. Then, use the returned `fileId` to index the file via the
`/index/file` endpoint. The file is then embedded and added to the vector store. If the file was already indexed, an
error is returned.

The file is read using Spring AIs `DocumentReaders`. The reader is chosen based on the file extension. If the
file extension is not supported, an error is returned. The
[
`DocumentReaderService`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/business/index/document/DocumentReaderService.java)
handles this logic.

Then the read `Document`s are added to the `EmbeddingBacklog`.

#### Websites

To index a website, use the `/index/website` endpoint. The website is then fetched by the backend and embedded. This is
also handled by the
[
`DocumentReaderService`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/business/index/document/DocumentReaderService.java).
If the website could not be fetched, an error is returned. This can happen if the URL is invalid, the website is not
reachable or if the website returns an error. This can also happen, if the website disallows crawling in any way.

Currently, only HTML websites via `http` or `https` are supported. If the URL uses a different protocol, an error is
returned. Also, if the url does not point to an HTML website, e.g. a PDF file, an error is returned.

Then the read `Document`s are added to the `EmbeddingBacklog`.

#### EmbeddingBacklog

The [
`EmbeddingBacklog`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/business/embedding/backlog/EmbeddingBacklog.java)
is a queue-like structure that holds `Document`s to be embedded and added to the vector store. The backlog is processed
by the [
`EmbeddingTaskExecutor`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/business/embedding/EmbeddingTaskExecutor.java)
in the background. The executor takes `Document`s from the backlog, embeds them and adds them to the vector store.

This mechanism was necessary, because embedding and adding to the vector store can take a long time. If a user tries to
index a large file or website, the request can take a long time to complete, causing a timeout.By using the backlog, the
request returns as soon as the `Document`s have been read from the source. At this point we can assume that there should
be no errors with the provided source.

This executor also handles retries in case of errors, like hitting the rate limit of the embedding model. If an error
occurs, the executor waits for a certain time and tries again. If the maximum number of retries is reached, the task is
deferred and tried again later. This ensures that temporary errors do not cause the embedding to fail. If too many
errors that are deemed unrecoverable occur, task executor thread is stopped. In this case data can be lost. A version
of the `EmbeddingBacklog` that persists its data can be implemented in the future to avoid data loss.

### Listing Sources

To list all indexed sources, use the `/sources` endpoint. This returns a list of all indexed sources.
This includes files and websites. Temporary files are not included in this list.

The `embedded` attribute of each source indicates, whether the source has been embedded and added to the vector store.
If the source is not yet embedded, it is still in the `EmbeddingBacklog` or is currently being processed by the
`EmbeddingTaskExecutor`.

The API also supports filtering the list of sources via a filter expression. However, currently this is not implemented
in the backend and will be ignored.

### Updating Sources

Currently, file sources cannot be updated.

Websites can be updated via the `/sources/websites/update` endpoint. This fetches the website again, reads it and adds
it to the `EmbeddingBacklog`. The old embeddings are deleted from the vector store. The new embeddings are added to the
vector store once the website has been read and processed by the `EmbeddingTaskExecutor`. The request returns as soon as
the website has been read and added to the backlog.

### Deleting Sources

To delete a source, use the `/sources` endpoint. Files are handled as described in
the [File States](#File-States) section.
Websites are always deleted permanently. The embeddings are removed from the vector store and the source is removed from
the database.

### Bootstrap-Indexing

The backend can index files from a directory on startup. This is called bootstrap-indexing. The directory is configured
via the `civicsage.bootstrap.data.directory` property. This directory can be an absolute or relative path.
If the property is not set or the directory does not exist, no files are indexed on startup.

Each file in the directory is indexed as a permanent file. If a file was already indexed, it is skipped.
The bootstrap-indexing is done asynchronously after the application has started. Thus, the application is available
immediately after startup.

Subdirectories are ignored.

## Switching Embedding Model

The embedding model can be configured via the properties described in the Configuration wiki page.
If the embedding model is changed, between restarts of the application, the existing embeddings in the vector store are
not valid anymore, since the similarity search is based on the embeddings from the specific model.

### Reindexing

If the application upon startup detects that the embedding model has changed, it automatically starts a reindexing
process.
This process reads all sources again and adds them to the `EmbeddingBacklog`. This is run after the bootstrap-indexing.
The old embeddings are not deleted from the vector store. They are still in the old table and available if switched back
to the old model. If sources are deleted, they are deleted from both tables.

This process can take a long time, depending on the number of sources and the speed of the embedding model.

It also fetches the content of all websites again. This may lead to different content being indexed, if the website
has changed since it was last indexed with the old model.

## Searching in Indexed Sources

The `/search` endpoint is implemented by the
[`SearchController`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/api/controller/SearchController.java). It
handles searching in the indexed sources.

The actual search is handled by the `VectorStore` and Spring AI.

A search consists of a query, filter expression, page size and page number.
The query is plain text.
Filter expressions are described in the
[Filter Expressions](https://github.com/uol-esis/CivicSage-Backend/wiki/Filter-Expressions) wiki page.
The page size and page number are optional and default to 20 and 0 respectively.

Filter expressions are validated before the search is executed. If the filter expression uses non-existing metadata
keys, an error is returned. The valid metadata keys are provided by the `/system/info` endpoint.

To improve performance for requests with the same query and filter expression but different page numbers, the backend
caches the results of the similarity search including 4 pages.

## Chat Interactions

### Creating a Chat

### Adding Embeddings

### Sending Messages

### Deleting a Chat

## Cleanup

### Files

### Chats

## System Endpoint

## Feedback

