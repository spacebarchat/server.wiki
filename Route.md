All routes are located in the directory ``/src/routes/`` and are loaded on start by a the [lambert-server](https://www.npmjs.com/package/lambert-server) package.

The HTTP API path is generated automatically based on the folder structure, so it is important that you name your files accordingly.

If you want to use URL Params like :id in e.g. /users/:id you need to use #  instead of colons for the folder/filename, because of file naming issues on windows.

index.ts files **won't** serve /api/index and instead alias the parent folder e.g. /api/

your file needs to default export a [express.Router()](https://expressjs.com/de/4x/api.html#router):
```ts
import { Router } from express
export default const router = Router();
```
now you can just use any regular express function on the router variable.

## Body Validation
We use a custom body validation logic from lambert-server to check if the JSON body is valid.

To import the function from /src/utils/instanceOf.ts use:
```ts
import { check } from "../../../../util/instanceOf";
```
Now you can use the middleware ``check`` for your routes by calling check with your Body Schema.

A Schema is a Object Structure with key-value objects that checks if the key is an instance of the value (class). You can specify optional parameters if you prefix the key with a ``$`` e.g.: { $captcha: String }, this will make the captcha property in the body optional.

Example:
```ts
import { check } from "../util/instanceOf";
const SCHEMA = { username: String, age: Number, $posts: [{ title: String }] }
app.post("/", check(SCHEMA), (req, res) => {});
```

### Check String Length


## Throw Errors

