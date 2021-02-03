All routes are located in the directory ``/src/routes/`` and are loaded on start.

The HTTP API path is generated automatically based on the folder structure, so it is important that you name your files accordingly.

If you want to use URL Params like :id in e.g. /users/:id you need to use #  instead of colons for the folder/filename, because of file naming issues on windows.

index.ts files **won't** serve /api/index and instead alias the parent folder e.g. /api/ 