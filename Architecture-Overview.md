## Tech Stack Used

The main stack used in Pivot consists of Vue.js, TypeScript, Python (FastAPI), Redis, PostgresSQL, Alembic, and TanStack.

### Vue.js 

Vue.js was selected to use as the frontend due to its quicker startup ability ability to track dependencies automatically and update only specific DOM nodes that change. Vue also offers a much easier composition API that works like standard TypeScript functions which avoid common issues that can be ran into when using React and its hooks. Lastly, Vue.js offers single file components which allows for a cleaner codebase as HTML templates, TypeScript logic, and scoped CSS cleanly separated from one another. 


### Python

Python offers the widest selection of tools to use in backend development when compared to any other language. Python also allows us to use FastAPI. FastAPI allows for native async/await support for handling concurrent webhooks, while mature task queues like Redis and Celery for managing retries, scheduled steps, and long-running background jobs straightforward which is critical for a workflow management platform.

### Redis

Using Redis for a workflow application gives us the ability to have low-latency task queuing, state storage, and real-time event coordination across distributed workers. Redis keeps data in memory and offers built-in data structures, so it can handles the workflow steps without slowing down the backend. Redis' Asynchronous task queues allows the queueing of workflow steps, background jobs, retries (if a workflow step fails), and other jobs that will be needed. Most importantly, Redis allows custom worker coordination that keeps operations atomic across multiple different worker instances. With Redis however, a memory tradeoff was made as when many workflows get made, large payload will take large amounts of memory which may cause expensive operations. 

### Alembic 

Any good project needs a system to control database revisions, and for Pivot we choose to go with Alembic. This was due to its compatibly with Python and FastAPI along with its ability to run revisions smoothly without many issues. 

### TanStack

TanStack remove a large amount of boiler-plate code from the codebase. It's `useQuery` function allows for route calls to remain reactive without extra code. Not to mention when used with query keys, it can invalidate data and query the database again when data has been mutated. This functionality also works across components, so many components can be updated by one function. 

It can cause issues as it requires injection hooks when called, so TanStack can only be used inside Vue files themselves. However this was a tradeoff we accepted when integrating as the benefits outweigh it. 
