# Collections

A collection is a database object containing links to files uploaded to estuary. It's a way for a user to organize their files in a directory-ish structure. For more information about collections see the [Working with Collections](https://docs.estuary.tech/tutorial-working-with-collections) tutorial.

- `collectionPath`: A path for a file inside a collection. A collection doesn't contain actual filesystem directories, but paths are strings used by the API to mock a filesystem-like structure since a collection in estuary is actually an unstructured bucket of files.
    - e.g.: `/dir1/subdir/`, `/dir1/subdir/myfile.txt`
- `coluuid` or `collection`: The UUID of a collection, which uniquely identifies it (unlike it's name).
    - e.g.: `f30c2e22-14a5-48b8-a3a4-93e41f72ed79`
- `pin`: An object containing information about a pin request. The pin might've been attempted on the main estuary node or on any shuttle connected to the main node. Nevertheless, the main estuary node contains the pin object for the pin attempt. The pin attempt might have its `status` set to `pinning` for hours before the pin is successful (`status: pinned`) or before it times out (`status: failed`).