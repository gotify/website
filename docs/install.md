# Installation

## Docker

Before starting, read the [Configuration](config.md) page if you, for example, want to use a different database.

```bash
$ docker run -p 80:80 -v /var/gotify/data:/app/data gotify/server
# or via GitHub registry
$ docker run -p 80:80 -v /var/gotify/data:/app/data ghcr.io/gotify/server
```

[gotify/server](https://hub.docker.com/r/gotify/server) and
[ghcr.io/gotify/server](https://github.com/gotify/server/pkgs/container/server)
are multi-arch Docker images supporting amd64, i386, arm64, armv7, and riscv64.

`/app/data` contains the database file (if SQLite is used), application images and certificates (if Let's Encrypt is enabled).
In this example the directory is mounted to `/var/gotify/data`, include this directory in your [backups](#backup).

The time zone inside the container is configurable via the `TZ` environment variable:

```bash
$ docker run -p 80:80 -e TZ="Europe/Berlin" -v /var/gotify/data:/app/data gotify/server
```

::: details Example docker-compose.yaml

```yml
---
services:
  gotify:
    image: gotify/server
    ports:
      - 8080:80
    environment:
      GOTIFY_DEFAULTUSER_PASS: 'admin'
    volumes:
      - './gotify_data:/app/data'
    # to run gotify as a dedicated user:
    # sudo chown -R 1234:1234 ./gotify_data
    # user: "1234:1234"
```

:::

## Binary

Latest version:
<a href="https://github.com/gotify/server/releases/latest">
<img alt="latest release" src="https://img.shields.io/github/release/gotify/server.svg">
</a>

### Supported Platforms

- linux-amd64 (64bit)
- linux-386 (32bit)
- linux-arm-7 (32bit, used for Raspberry Pi)
- linux-arm64 (ARMv8)
- linux-riscv64 (RISC-V)
- windows-386.exe (32bit)
- windows-amd64.exe (64bit)

Download the zip with the binary for your platform from [gotify/server Releases](https://github.com/gotify/server/releases).

This tutorial uses placeholders for the version and the platform.
You have to replace `{VERSION}` with the most recent version and `{PLATFORM}` with one of the supported platforms.

```bash
$ wget https://github.com/gotify/server/releases/download/v{VERSION}/gotify-{PLATFORM}.zip
```

Unzip the archive.

```bash
$ unzip gotify-{PLATFORM}.zip
```

Make the binary executable.

```bash
$ chmod +x gotify-{PLATFORM}
```

Execute gotify/server. By default it listens on port 80, which requires sudo.

Before starting, read the [Configuration](config.md) page if you, for example, want to change the port or use a different database.

```bash
$ sudo ./gotify-{PLATFORM}
```

## Backup

Back up the data directory (`/app/data` in Docker, `data/` in the working directory unless you changed the paths).
It holds the application images, plugins, certificates and, with SQLite, the database.
Also keep a copy of your env file (`gotify-server.env` or `/etc/gotify/server.env`)
or the environment variables you pass to the container.

With SQLite, stop gotify before copying the directory, so you don't copy the database mid-write.
To back up the database while gotify is running, use the `sqlite3` CLI on the host instead:

```bash
$ sudo sqlite3 /var/gotify/data/gotify.db ".backup '/path/to/backup/gotify.db'"
```

With MySQL or PostgreSQL, messages, applications, clients and users live in the
database server, so dump the database as well:

```bash
# PostgreSQL
$ pg_dump -Fc -U gotify gotifydb > gotify.dump
# MySQL / MariaDB
$ mysqldump --single-transaction -u gotify -p gotifydb > gotify.sql
```

To restore, stop gotify, copy the data directory back, then restore the database if you use
MySQL or PostgreSQL:

```bash
# PostgreSQL
$ pg_restore --clean --if-exists -U gotify -d gotifydb gotify.dump
# MySQL / MariaDB
$ mysql -u gotify -p gotifydb < gotify.sql
```

If gotify runs as a dedicated user, like `1234:1234` in the docker-compose
example above, give the restored directory back to that user before starting it:

```bash
$ sudo chown -R 1234:1234 /var/gotify/data
```

## Source

See [build](build.md).
