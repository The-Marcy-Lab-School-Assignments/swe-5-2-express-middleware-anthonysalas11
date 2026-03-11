# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:
When express is described as wrapping `node:http` it means that it is built off of nodes built in HTTP module making common task easier and cleaner.In `node:http` handling `GET /api/users` would require manually using `req.method === GET` and `req.url === /api/users` inside a callback and then writing headers before sending a response.in Express you would condense that the `app.get("/api/users",(req,res) => {}) and express handles the method and path matching for you.Express sets defaults for headers and gives methods like `res.json()`which stringifies an object to JSON and sets`content-type:application/json` in one call.

---

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

**middleware** are functions that sit between the incoming request and final response,executing in an orderly manner.Each one receives a `req`,`res`, and `next()` and either sends a response or calls `next()`.**Middleware** handles parsing JSON request bodies,logging, or authentication.**Controllers** read from a data source and sends back a response with `res.json()` and `res.end()`.**Middleware** prepares and validates the request while **controllers** are the final destination that produces the response for that given route.

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:
Both **query strings** and **route parameters** are ways of passing variable data to the sever via url and both are accessible on the `req` obj in express.They differ in position and purpose.**route parameters** are embedded directly into the url path and are accessed through`req.params.id`, identifying which specific resource is being requested.**query strings** come after `?` in a URL.They are accessed via `req.query` suited for options that modify a collection.

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:
when a client-side application fetches from a relative path`/api/quotes`, the browser will resolve it against the same host and port that served the html page.fetching from a full url like `https://dog.ceo/api/breeds/image/random` targets a different origin and requires the external server to include the appropriate CORS header to permit the request.we avoid hardcoding
`http://localhost:8080/api/quotes` in client-side fetch calls because that address only exist during local development.
