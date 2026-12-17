# Oracle XE 21c Sample Schemas in Docker

A one-command, containerized Oracle Database XE 21c pre-loaded with the official HR and Customer Orders sample schemas.

![Oracle](https://img.shields.io/badge/Oracle%20Database-XE%2021c-F80000?logo=oracle&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-container-2496ED?logo=docker&logoColor=white)
![SQL](https://img.shields.io/badge/SQL%20%26%20PL%2FSQL-sample%20schemas-336791)
![Bash](https://img.shields.io/badge/Bash-scripts-4EAA25?logo=gnubash&logoColor=white)

## Overview

Setting up Oracle locally usually means a heavy installer and interactive schema scripts. This project
packages Oracle Database XE 21c (the `gvenzl/oracle-xe:21-slim` image) together with the official
Oracle Sample Schemas, and installs **Human Resources (HR)** and **Customer Orders (CO)** automatically
the first time the container starts. The schema install scripts were adjusted to run non-interactively,
so there are no prompts to answer.

It is handy for practising SQL and PL/SQL, testing JDBC/ORM code against a real Oracle database, or
demos.

## Features

- Oracle Database XE 21c (slim image), exposed on port `1521`, pluggable database `XEPDB1`.
- Automatic, silent installation of the **HR** and **CO** schemas on first boot via
  `/container-entrypoint-initdb.d/`.
- Schema users are unlocked and given known passwords after install.
- The full Oracle `db-sample-schemas` set (HR, CO, Order Entry, Product Media, Sales History) is
  bundled in the image, so other schemas can be installed manually.
- Small lifecycle scripts for build, run, logs, stop and cleanup.

## Tech Stack

| Component   | Details                                          |
| ----------- | ------------------------------------------------ |
| Database    | Oracle Database XE 21c (`gvenzl/oracle-xe:21-slim`) |
| Schemas     | Oracle Sample Schemas: HR, CO (others bundled)   |
| Container   | Docker                                           |
| Scripting   | Bash, SQL*Plus                                    |

## Project Structure

```
docker-oracle/
├── Dockerfile                 # Base image, copies schemas and the init script
├── setup/install_schemas.sh   # Runs on first start: installs HR and CO, unlocks users
├── db-sample-schemas/         # Oracle's official sample schema scripts and data
├── build-image.sh             # Build the oracle-demo image
├── run-oracle.sh              # Run the container on port 1521
├── db-logs.sh                 # Follow container logs
├── stop-oracle.sh             # Stop the container
└── cleanup.sh                 # Remove container and image
```

## Getting Started

**Prerequisites:** Docker (the scripts call `sudo docker`).

```bash
./build-image.sh   # build the oracle-demo image
./run-oracle.sh    # start the database in the background
./db-logs.sh       # watch initialisation; wait for the schema install to finish
```

First boot can take a few minutes while the database is extracted and the schemas are installed.

### Scripts

| Script             | What it does                                                         |
| ------------------ | -------------------------------------------------------------------- |
| `./build-image.sh` | Removes any existing `oracle-demo` image and builds a fresh one      |
| `./run-oracle.sh`  | Removes any existing `oracle-demo` container and starts a new one    |
| `./db-logs.sh`     | Streams the container logs (Ctrl+C to stop)                          |
| `./stop-oracle.sh` | Stops the container; data is kept inside it                          |
| `./cleanup.sh`     | Force-removes the container and the image                            |

> **Data persistence:** the database lives inside the container (no volume is mounted). After
> `./stop-oracle.sh`, restart with `sudo docker start oracle-demo` to keep your data;
> `./run-oracle.sh` and `./cleanup.sh` recreate or remove the container and start from a fresh database.

## Connecting to the Database

Use any SQL client (Oracle SQL Developer, DBeaver, SQL*Plus, JDBC):

- **Host:** `localhost`
- **Port:** `1521`
- **Service name:** `XEPDB1` (select *Service Name*, not SID)

| User / role            | Username          | Password | Notes                                             |
| ---------------------- | ----------------- | -------- | ------------------------------------------------- |
| System administrator   | `sys` or `system` | `oracle` | Use the `SYSDBA` role for `sys`                   |
| Human Resources schema | `hr`              | `hr`     | Tables such as `EMPLOYEES`, `DEPARTMENTS`         |
| Customer Orders schema | `co`              | `co`     | JSON-enabled schema (`ORDERS`, `INVENTORY`, ...)  |

JDBC URL: `jdbc:oracle:thin:@//localhost:1521/XEPDB1`

> These credentials are for local development only.

## How It Works

1. The `Dockerfile` starts from `gvenzl/oracle-xe:21-slim` and sets the admin password.
2. It copies the `db-sample-schemas` folder into the image.
3. It copies `setup/install_schemas.sh` into `/container-entrypoint-initdb.d/`.
4. On the very first start, the `gvenzl` image runs that script, which calls the HR and CO install
   scripts through SQL*Plus and then unlocks the `hr` and `co` users.

## Credits

The sample schemas in `db-sample-schemas/` come from Oracle's
[db-sample-schemas](https://github.com/oracle-samples/db-sample-schemas) project and keep their
original license (`db-sample-schemas/LICENSE.txt`). The base image is
[gvenzl/oracle-xe](https://hub.docker.com/r/gvenzl/oracle-xe).

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
