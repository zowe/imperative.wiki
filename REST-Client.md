Imperative comes with a package to aide in consuming REST APIs.  Although there are
many packages to call a REST API, the built-in REST Client package provides features to:
* automatically log HTTP(s) calls
* encapsulate & promisify Node.js' http(s) runtime methods
* capture node-report for unexpected errors
* work with the "session" management package to store and use cookies for repeated REST calls

To call a rest API using the Rest Client, you define a "Session" which controls connection information for things like:
* hostname
* port
* http / https
* no, basic, or token auth
* etc.

After creating a "Session" invoke RestClient with the proper HTTP verb method and according to whether a string or JSON 
response is expected.

### Example:  HTTP GET string content from a public API:

```typescript
import { Session, RestClient } from "imperative-cli";

// define "session" (e.g. how to connect) for non-authenticated endpoint
const session = new Session({ hostname: "jsonplaceholder.typicode.com" });

// REST GET - call "/users" URI / endpoint - on fulfilled, "users" will contain text user response
const users = await RestClient.getExpectString(session, "/users");
```

### Example: HTTP POST JSON payload and get JSON response from a public API:

```typescript
import { Session, RestClient, Logger } from "imperative-cli";

// describe server input & response object
interface IPost {
    id?: number;
    userId: number;
    title: string;
    body: string;
}

// basic auth session example
const session = new Session({ hostname: "jsonplaceholder.typicode.com", type: "basic", user: "someUser", password: "somePass" });

// input POST data
const postData: IPost = { userId: 1, title: "some title", body: "some content" };

// REST POST - provide payload and an extra HTTP header
const postResponse = await RestClient.postExpectJSON<IPost>(session, "/posts", [{ "Content-Type": "application/json" }], postData);

// log server response id
Logger.getConsoleLogger().debug("Id is: " + postResponse.id);
```
