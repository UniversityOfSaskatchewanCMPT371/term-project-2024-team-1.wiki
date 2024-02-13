Speaker/Host: Thai

Attendees: everyone except Devam.

# How to access remote server & useful commands

### How to get into the remote server

`ssh <NSID>@tuxworld.usask.ca`, then USE YOUR SCHOOL PASSWORD
`ssh <NSID>@casi-survey`, then USE THE PASSWORD CREATED

### NGINX Service

The service name is `nginx`.
You can check a list of ALL running services using `systemctl --state=running --type=service`.
You will not have access to higher `systemctl` commands right now such as `stop`, `start`, `restart`.

Configuration for `nginx` is in the direction `/etc/nginx`.
Service file for `nginx` is at `/lib/systemd/system/nginx.service`.

`systemctl start nginx`
`systemctl stop nginx`
`systemctl restart nginx`

Part of the deploy step will involve figuring out how the remote machine will pull once we push to `master`.

SSL is already set up for us. It is also set to automatically update.

If possible, I will give `sudo` to 1 or 2 people so they can manage and deal with the server.

# Back end set up

We're using the hexagonal architecture, which means we will effectively have 3 layers
- Adapter
	- Implementations of external dependencies/technologies
	- The "entry/exit" point of our application, so REST controller/endpoints are here
- Application
	- Core business logic, independent of external technologies used
	- Does not matter if you use SQL or MongoDB, should still work the same
- Domain
	- Entities, model objects, DTOs, DAOs, interfaces, factories, builders
	- Basically the base building blocks of the system

It is key that the logic to talk to the "outside world" ONLY occurs in the adapter layer.

Dependency injection is powerful for injecting concrete implementation of technologies into interfaces.
**IMPORTANT THAT YOU DEFINE INTERFACES!!! THIS WILL ALLOW US TO TEST MORE ROBUSTLY AND HAVE A UNIFORM INTERFACE**

**DEPENDENCY INJECTION IS VERY IMPORANT, HEXAGONAL ARCHITECTURE ALLOWS US TO TAKE ADVANTAGE OF THIS**.

- You will create interfaces in the **domain** layer. Implement that interface in the **adapter** layer.
- We make use of the interfaces via **dependency injection**.
	- This means that we **inject** the concrete implementation that lives in the **adapter** layer into the interfaces.
- Business logic and services resides in the **application** layer.
`IUserRepository <interface>`
`UserSQLRepository <class>`
```javascript
// ...pretend this is some service/facade class...
<?> userRepo;
constructor(@inject <?> userRepo){
	this.userRepo = userRepo;
}

```


Dependency injections **should** be defined in a separate file. Currently, everything you see in the back-end is simply prototype and test. It is most likely **NOT** following proper conventions.


Config files for the backend needs to be setup.
- `development.env` and `production.env`

# Database

DO NOT do any modifying SQL scripts on the production database unless you are absolutely sure of it.
There are 2 styles of delete we can use:
- Soft delete: setting a row's `deleted` to true so it will be filtered out by the `SELECT` statements.
- Hard delete: completely deleting the row from the table.
There are pros and cons to both these approaches

Database still needs to be set up
- Set it up locally first with the correct constraints, foreign keys, fields, tables, etc., then using a DB migration package, push that change into the repo so it reflects to everyone's database

An example DB migration package is flyway.

# Git best practices

ALWAYS, ALWAYS, ALWAYS PULL before you do anything.
**NEVER** use force push onto a shared branch, especially so on a public branch
- If you're working on a private branch with someone, make sure it's safe to force push or you'll have wiped out their work

If you ever lose your work via git either through `reset` or someone's force push, you can recover it using `reflog`.

Before you make a pull request, always rebase/squash your relevant commits.
- This is especially important if you're putting down a "WIP" or temp commit or something because you need to switch off to another branch

Stop merging `node_modules`, make use of the `.gitignore` file
- ignore your relevant IDE's configuration folder. For example `.idea` (or whatever webstorm's equivalent is) should be ignored if you're using jetbrain's IDE.

Relevant and atomic commits
- Each commit should describe one piece of work and one topic.
- DO NOT commit multiple topics and/or random files

Branch names should be `I<ISSUE_NUMBER>` or `ISSUE<ISSUE_NUMBER>`.

ONLY make a PR to `development` since we are using GitFlow workflow. Similarly, you should only branch from `development`.


# Coding best practices

Whatever you learned from 353 and 370.
Readable names, self-documenting code (no comments).
Follow the convention the team has. I've setup ESLint to complain and fail if you don't follow conventions.
- Check the ESLint config file to see all the rules. There are also implicit rules that are default to TS and ESLint
- Get GitLens and ESLint plugin from VSC marketplace


# CI/CD


The process is
- Commit your changes and make a pull request
- Pull request accepted, trigger GitHub Actions (GHA)
- GHA builds (which involves testing and linting as packaged part of this step if we use Docker)
- GHA deploys to production


Since we have `dev` and `master` branch, possibly will require 2 CI pipelines
- One for merging `feature` branches into `dev`
- One for merging `dev` into `master`

Need CD pipeline to deploy to production server

Currently, in one of the CI pipeline, it is building a docker image which involves running tests.
- Currently, we are using Docker because it allows us to spin up a MySQL instance quickly without having to manually download MySQL


[CI Setup without Docker](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-nodejs)
[CI Setup with docker](https://docs.docker.com/language/nodejs/configure-ci-cd/)


# REST API

CRUD
- Create (POST)
- Read (GET)
- Update (PUT or PATCH)
- Delete (DELETE)

**DO NOT** use verbs when designing API endpoints

`/api/v1/getAllUsers` ❌👎👎👎
`/api/v1/users` ✅👍👍👍

`/api/v1/getUserId/5` ❌👎👎👎
`/api/v1/users/:id` ✅👍👍👍

`/api/v1/getUserId/5/sask` ❌👎👎👎
`/api/v1/users/:id?location=sask` ✅👍👍👍



Path parameters vs query parameters is very subtle
- Using one or the other is often case by case situation
In general:
- Path parameters are used to identify the resource
- Query parameters are used to query, sort or filter the resources

Use JSON format for your API requests

Use correct status codes

Headers are important



# Team Best Practices that we aren't doing

Standups
- Could be daily, or every 2 days
- Doesn't take long, only ~5 minutes
- Share what you're working on and any issues you encounter
- Good way to gauge process and identify problems
- Also a way to hold everyone accountable for their tasks

Kickoffs
- Determine what needs to be done this iteration/sprint
- Longer than standup

Retros
- Go over what went well and what didn't go well

## Kickoffs and Retros should not be more than 30 minutes
