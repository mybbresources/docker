# MyBB Docker image

MyBB 1.8.41 on PHP 8.3 and Apache, with the MyBB Resources tools included: the
plugin repository, tooling core, the `mybb` command and the MyBB Forums plugin.

## Run

The image needs a MySQL or MariaDB server. This `compose.yaml` starts both:

```yaml
services:
  mybb:
    image: ghcr.io/mybbresources/docker:latest
    ports: ["8080:80"]
    volumes: ["mybb:/var/www/html"]
    depends_on: [db]
  db:
    image: mariadb:11.4
    environment:
      MARIADB_DATABASE: mybb
      MARIADB_USER: mybb
      MARIADB_PASSWORD: change-me
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    volumes: ["db:/var/lib/mysql"]
volumes:
  mybb:
  db:
```

Open http://localhost:8080 and finish the MyBB installer with `db` as the
database server. The installer writes `install/lock`; restart the container
afterwards so `inc/config.php` becomes read-only to the web server.

## How it behaves

- MyBB is copied into the volume only when it is empty. A newer image does not
  upgrade an existing board; follow the MyBB upgrade steps for that.
- On each start, everything except `cache`, `uploads` and `inc/settings.php` is
  made read-only to the web server. Install plugins from the command line:
  `docker compose exec mybb php inc/plugins/data/mybb-tooling/bin/mybb`.
- `/install` is blocked once `install/lock` exists. PHP does not run in `cache`
  or `uploads`.

## Tags

`latest` and `sha-<commit>` follow the main branch. `1.8.41-<revision>` is a
release, and `1.8.41` points to its newest revision.

[![advertisement](https://ads.servead.net/i/893efbde-d867-4c6a-b2bd-adbbebc87d33.svg)](https://ads.servead.net/c/893efbde-d867-4c6a-b2bd-adbbebc87d33)
