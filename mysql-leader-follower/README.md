# MySQL Leader-Follower Cluster & Monk

This repository contains Monk.io template to deploy MySQL system either locally or on cloud of your choice (AWS, GCP, Azure, Digital Ocean).

## Prerequisites

- [Install Monk](https://docs.monk.io/docs/get-monk)
- [Register and Login Monk](https://docs.monk.io/docs/acc-and-auth)
- [Add Cloud Provider](https://docs.monk.io/docs/cloud-provider)
- [Add Instance](https://docs.monk.io/docs/multi-cloud)

## Make sure monkd is running

```bash
foo@bar:~$ monk status
daemon: ready
auth: logged in
not connected to cluster
```

## Clone Repository

```bash
git clone https://github.com/monk-io/monk-mysql
```

## Load Template

```bash
cd monk-mysql/mysql-leader-follower
monk load MANIFEST
```

## Let's take a look at the themes I have installed

```bash
foo@bar:~$ monk list mysql-leader-follower
✔ Got the list
Type      Template                              Repository  Version  Tags
runnable  monk-mysql-leader-follower/configure  local       -        -
runnable  monk-mysql-leader-follower/leader     local       -        -
runnable  monk-mysql-leader-follower/follower1  local       -        -
runnable  monk-mysql-leader-follower/follower2  local       -        -
group     monk-mysql-leader-follower/stack      local       -        -

```

## Deploy Stack

```bash
foo@bar:~$ monk run monk-mysql-leader-follower/stack
? Select tag to run [local/monk-mysql-leader-follower/stack] on: mysql
✔ Starting the job: local/monk-mysql-leader-follower/stack... DONE
✔ Preparing nodes DONE
✔ Checking/pulling images...
✔ [================================================] 100% docker.io/library/mysql:8.0 db-3
✔ [================================================] 100% docker.io/library/mysql:8.0 db-2
✔ [================================================] 100% docker.io/library/mysql:8.0 db-1
✔ Checking/pulling images DONE
✔ Starting containers DONE
✔ Starting containers DONE
✔ Starting containers DONE
✔ Started local/monk-mysql-leader-follower/stack

🔩 templates/local/monk-mysql-leader-follower/stack
 ├─🧊 Peer db-3
 │  └─🔩 templates/local/monk-mysql-leader-follower/follower1
 │     └─📦 mysql-leader-follower-follower1-mysql-follower-1
 │        ├─🧩 docker.io/library/mysql:8.0
 │        ├─💾 /mnt/mysql/mysql -> /var/lib/mysql
 │        └─🔌 open 13.48.128.185:3307 (0.0.0.0:3307) -> 3306
 ├─🧊 Peer db-2
 │  └─🔩 templates/local/monk-mysql-leader-follower/leader
 │     └─📦 mysql-leader-follower-leader-mysql-leader
 │        ├─🧩 docker.io/library/mysql:8.0
 │        ├─💾 /mnt/mysql/mysql -> /var/lib/mysql
 │        └─🔌 open 13.49.183.253:3306 (0.0.0.0:3306) -> 3306
 └─🧊 Peer db-1
    ├─🔩 templates/local/monk-mysql-leader-follower/configure
    │  └─📦 mysql-leader-follower-configure-mysql-configure
    │     └─🧩 docker.io/library/mysql:8.0
    └─🔩 templates/local/monk-mysql-leader-follower/follower2
       └─📦 mysql-leader-follower-follower2-mysql-follower-2
          ├─🧩 docker.io/library/mysql:8.0
          ├─💾 /mnt/mysql/mysql -> /var/lib/mysql
          └─🔌 open 13.48.49.67:3308 (0.0.0.0:3308) -> 3306

💡 You can inspect and manage your above stack with these commands:
 monk logs (-f) local/monk-mysql-leader-follower/stack - Inspect logs
 monk shell     local/monk-mysql-leader-follower/stack - Connect to the container's shell
 monk do        local/monk-mysql-leader-follower/stack/action_name - Run defined action (if exists)
💡 Check monk help for more!
```

## Variables

The variables are in `stack.yml` file. You can quickly setup by editing the values here.

| Variable                        | Description                               |
| ------------------------------- | ----------------------------------------- |
| mysql_database_user             | Database username that wordpress will use |
| mysql_database_root_password    | Database authorized user password         |
| mysql_database_password         | Database password that wordpress will use |
| server_name                     | The domain name you want to run           |
| mysql_image_tag                 | The mysql version you want to use         |
| mysql_database_name             | Database name that wordpress will use     |
| mysql_database_data_volume_path | MySQL Data directory                      |
| mysql_database_data_volume_size | MySQL Data Storage Size                   |
| mysql_database_repl_user        | MySQL Replication user                    |
| mysql_database_repl_password    | MySQL Replication password                |
| mysql_database_monitor_user     | MySQL Monitor user                        |
| mysql_database_repl_password    | MySQL Monitor password                    |
| mysql_leader_database_port      | MySQL Leader Port                         |
| mysql_follower1_database_port   | MySQL Follower1 Port                      |
| mysql_follower2_database_port   | MySQL Follower2 Port                      |

## Stop, remove and clean up workloads and templates

```bash
monk purge -x monk-mysql/stack monk-mysql/mysql
```

