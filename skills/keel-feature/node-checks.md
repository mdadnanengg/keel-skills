# Node and TypeScript checks

Answer each question about the diff: yes, no, or does not apply. A "no" is a finding.

## Input

- Is data from a request, a form or an environment variable checked before it is used?
- Is a missing, empty, wrong-typed or far too large value refused with a clear message?
- Is the user's right to read or change this record checked on the server?

## Errors

- Is each error handled where it can really happen, and is there no handler for one that cannot?
- Does a failed request return a status and a message that say what went wrong?
- Do messages to the client leave out stack traces, queries and other internals?
- Is no error swallowed without a reason that the code shows?

## Async

- Is every promise awaited, returned or deliberately left to run, with its failure handled?
- Do steps that depend on each other run in order?
- If one step fails halfway, is the stored data still right?

## Data

- Is every schema or migration change named in the report?
- Does each query that could return many rows have a limit?
- Does a loop avoid one query per item where a single query would do?

## Secrets and noise

- Is the diff free of keys, tokens, passwords and personal data?
- Is it free of debug output, commented-out code and leftover test data?

## Framework

- **Express:** Does an error in an async handler reach the error handler: by itself in version 5, through `next` in version 4?
- **Express:** Does every path through a handler send exactly one response?
- **NestJS:** Is incoming data described by a DTO and validated by a pipe that drops unknown fields?
- **NestJS:** Does a route that needs a signed-in user or a role have its guard?
- **NestJS:** Is each new provider registered in its module, and exported when another module uses it?
- **Next.js:** Do secrets and database code stay out of client components and out of `NEXT_PUBLIC_` variables?
- **Next.js:** Does each server action and route handler check the user itself?
- **Next.js:** Is cached data refreshed after a write, and is one user's data never cached for another?
- **Prisma:** Does a change to the schema come with its migration?
- **Prisma:** Do raw queries pass values as parameters instead of building a string?
- **Prisma:** Do writes that must succeed together run in one transaction?
- **Mongoose:** Is a value from a request kept from adding query operators to a filter?
- **Mongoose:** Do update calls run the schema's validators where its rules matter?
- **Mongoose:** Is a duplicate key error handled where a field is unique?
