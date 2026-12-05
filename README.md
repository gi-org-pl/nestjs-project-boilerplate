![nestjs-project-boilerplate header](https://raw.githubusercontent.com/gi-org-pl/nestjs-project-boilerplate/main/.github/image/header.png)

# Nest.js project boilerplate nestjs-project-boilerplate

## Repository contents

Repository contains boilerplate project using Nest.js.

Project is using Node.js and TypeScript in versions listed below:

| Technology | Version |
| ---------- | ------- |
| Node.js    | 24.10   |
| TypeScript | 5.8     |

Main dependencies are Nest.js and Prisma ORM in versions listed below.

| Vendor  | Version |
| ------- | ------- |
| Nest.js | ^11.1   |
| Prisma  | ^6.7.0  |

## Infrastructure

We use the following services:

- AWS EC2 instance with Dokku, with:
    - app container (docker container locally)
    - PostgreSQL database (PostgreSQL container locally)

Locally, they are set up using `docker compose`.

### Setting project up

This app uses docker-based virtualization to run. In order to set up project, follow these steps:

1. Clone project by running:
    ```shell
    git clone git@github.com:oskarbarcz/nestjs-project-boilerplate.git
    ```
2. Prepare environment variable file by copying .env.dist to .env and fill it with your data.
    ```shell
    cd nestjs-project-boilerplate
    cp .env.dist .env
    ```
3. Use `docker compose` to set up the environment

    ```shell
    docker compose up -d --build
    ```

    Packages, database schema, seed data will be configured automatically.

4. Your project should be up and running. Open browser and go to http://localhost/api to see the api documentation.
   You can preview app logs by running:
    ```shell
    docker compose logs -f app
    ```

### Running the project tips

> **Do not execute NPM or any other commands regarding project from your host machine, use container shell instead.**
> For example, to generate Prisma schema run:
>
> ```shell
> docker compose exec app npm run lint
> ```
>
> It will execute the `npm run lint` command in the container shell.

To shut down the containers run:

```shell
docker compose down
```

## Testing

To run tests, execute the following commands:

```bash
# unit tests
$ docker compose exec app npm run test

# functional tests
$ docker compose exec app npm run test:functional
```

We use **Jest** for unit tests, and **cucumber-js** for functional tests. Unit tests are stored in the `src` directory
just near the tested module, while functional tests are stored in the `features` directory.

## Release & deploy

> Title every pull request as a [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/), such as
> `feat: Add the results export`, `fix(auth): Reject expired tokens` or `feat!: Drop the v1 endpoints`, and do not edit
> `version` in `package.json`. The `version` check sets it on the pull request, one step above `main`: `feat` raises the
> minor version, a `!` before the colon the major version, and every other type (`build`, `chore`, `ci`, `docs`, `fix`,
> `perf`, `refactor`, `revert`, `style`, `test`) the patch version. Any other title fails the check. The check commits
> to the pull request branch, and after every merge to `main` it merges `main` into the other open pull requests, so
> pull before you push. Pull requests are squash-merged under their title, one feature per commit.
>
> Outside the `gi-org-pl` organization, for example in a repository created from this template in a personal account,
> the `version` check is skipped. Bump `version` in `package.json` by hand there, and run `npm install` inside the
> docker container to update `package-lock.json`: CI fails when the version was already released.
