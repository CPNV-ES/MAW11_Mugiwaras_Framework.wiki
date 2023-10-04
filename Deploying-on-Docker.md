# Prerequisites
To get started, you only need to install [Docker desktop](https://www.docker.com/products/docker-desktop).

## Getting started on Windows
Before we create the application on your Windows machine, make sure to install [Docker desktop](https://www.docker.com/products/docker-desktop).
Next, you should ensure that Windows Subsystem for Linux 2 (WSL2) is installed and enabled. WSL allows you to run Linux binary executables natively on Windows 10 & 11. Information on how to install and enable WSL2 can be found within Microsoft's [developer environment documentation](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

> After installing and enabling WSL2, you should ensure that Docker Desktop is [configured to use the WSL2 backend](https://docs.docker.com/docker-for-windows/wsl/).

Once everything is set up, you are ready to clone the repository.

## Cloning the repository release branch

You are now able to clone the latest release on the repository by using the following command.

```
git clone -b release https://github.com/CPNV-ES/MAW11_Mugiwaras_Framework.git
```

The option `-b` stands for `--branch` that specifies the branch to clone.

## Building the image
In this project, there is a Dockerfile to build a tweaked PHP web server that also install composer and all the project dependencies.

Before creating the container, you have to copy the file `.env.example` to a `.env` file. This file contains all the environment variables needed for the creation of the containers. You can find a definition of all the [env variables here](https://github.com/CPNV-ES/MAW11_Mugiwaras_Framework/wiki/Deploying-on-Docker#environment-variables)

Fortunately, you are not forced to build the image separately. You can just open your terminal at the root of the repository and run the following command:
```
docker compose up --build -d
```
The option `--build` build images before starting the containers.
The option `-d` stands for `--detach` that allows you to run the container in background
you can see more on [docker compose up here](https://docs.docker.com/engine/reference/commandline/compose_up/).

## Initializing a database
To initialize a database on the first start of the container, we're using the mysql image `docker-entrypoint-initdb.d` see more on the [official mysql image page](https://hub.docker.com/_/mysql).

As `app/database` should contain all the MySQL scripts to create the database tables, you want to insert all your script there. We **highly recommend** you to name your file after a **sorted name order** because these initialization files will be executed in sorted name order as defined by the current locale. So you should be sure that the order of execution is correct.

Once your scripts are in the database folder and in the right order, you can create your containers with a simple `docker compose up`.

> **Warning**: scripts in /docker-entrypoint-initdb.d are only run if you start the container with a data directory that is empty; any pre-existing database will be left untouched on container startup. One common problem is that if one of your /docker-entrypoint-initdb.d scripts fails (which will cause the entrypoint script to exit) and your orchestrator restarts the container with the already initialized data directory, it will not continue on with your scripts

# Environment variables
- APP_NAME: Define the name of your application
- APP_HOST: Define the ip address on which the app is running
- DB_HOST: Define the database host **Will be removed in the next release**
- DB_PORT: Define the port of the database
- DB_DATABASE: Define the name of the database used for the creation
- DB_USERNAME: Define the username of the database user
- DB_PASSWORD: Define the DB's user password
- DB_ROOT_PASSWORD: Define the DB's root password 