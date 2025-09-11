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

## Uploading and Downloading Files

Files are handled by the `/files` endpoint, which is implemented by the [`FilesController`](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/api/controller/FilesController.java).

[FileSource](../blob/dev/src/main/java/de/uol/pgdoener/civicsage/business/source/FileSource.java)
