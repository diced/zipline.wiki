Get ready, because this page will have a lot of information.

## Table of Contents

1. [Prerequisites](#prerequisites)
   1. [Node](#node--typescript)
   2. [Common Databases](#common-databases)
   3. [Installing Database Drivers](#installing-database-drivers)
      1. [PostgreSQL](#getting-postgresql-drivers)
      2. [CockroachDB](#getting-cockroachdb-drivers)
      3. [MySQL](#getting-mysql-drivers)
      4. [MariaDB](#getting-mariadb-drivers)
      5. [Microsoft SQL Server](#getting-microsoft-sql-drivers)
2. [Updating TypeX](#updating-typex)
3. [Installation](#installation)
   1. [Get the Source](#get-the-source--install-dependencies)
   2. [Setting up configurations](#configuration-options)
      1. [Upload Size](#upload)
      2. [User Settings](#user-settings)
      3. [Site Settings](#site-settings)
      4. [SSL Settings](#site-ssl-settings)
      5. [Administrator user](#administrator-user)
      6. [Database configuration](#database-configuration)
      7. [Session Secret](#session-secret)
      8. [Particles.JS](#meta-configuration)
   4. [Compiling Source](#compiling-typescript-for-running)
   5. [Running Compiled Source](#running-compiled-source)

## Prerequisites

Dependencies needed for running TypeX

### Node & Typescript

Node.JS is what runs the show, and you will need it before anything else. Install it [here](https://nodejs.org)

Once Node is installed install Typescript by doing

```sh
npm i typescript -g
```

Verify your installation by running these commands

```sh
tsc -v
npm -v
node -v
```

They should all output something along the lines of

```sh
-> tsc -v
Version 3.8.3
-> npm -v
node 6.14.4
-> node -v
v13.13.0
```

### Common Databases

- [PostgreSQL](https://www.postgresql.org/ "PostgresSQL")
- [CockroachDB](https://www.cockroachlabs.com/ "Cockroach Labs")
- [MySQL](https://www.mysql.com/ "MySQL")
- [MariaDB](https://www.mariadb.com/ "MariaDB")
- [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server/ "Microsoft SQL Server")
- [MongoDB](https://www.mongodb.com/ "MongoDB") (Coming soon!)

(check out [this](https://github.com/typeorm/typeorm/blob/master/docs/connection-options.md) for all types, you will need to use a different ORM config later on, view [this](https://github.com/typeorm/typeorm/blob/master/docs/connection-options.md#common-connection-options) for every option, more on this on Database configuration setup step)

### Installing Database Drivers

In this installation step, you will be installing the drivers of your choice database.

#### Getting PostgreSQL Drivers

Run the following command in order to get PostgreSQL drivers

```sh
npm i pg --save-dev
```

#### Getting CockroachDB Drivers

Run the following command in order to get CockroachDB drivers

```sh
npm i cockroachdb --save-dev
```

#### Getting MySQL Drivers

Run the following command in order to get MySQL drivers

```sh
npm i mysql --save-dev
```

#### Getting MariaDB Drivers

Run the following command in order to get MariaDB drivers

```sh
npm i mariadb --save-dev
```

#### Getting Microsoft SQL Drivers

Run the following command in order to get Microsoft SQL drivers

```sh
npm i mssql --save-dev
```

## Updating TypeX

Updating TypeX, is very simple. You can use this one-liner to update and compile code.

1. Run the following in the `typex` directory, if there were config changes, you should change them before this command.

```sh
git pull && tsc -p .
```

2. After that, you just need to restart the process for changes to take effect.

## Installation

Now that you have considered what prerequisites you would like, lets actually install this! This installation is based on Linux systems, yet will work on both MacOSX and Windows with their respective commands

### Get the Source & Install Dependencies

```sh
git clone https://github.com/dicedtomatoreal/typex
cd typex
tsc -p .
npm start
```

### Compiling Typescript for running

Compile the Typescript code before running the code, or you can run it with `ts-node` which is not recommended. **_MAKE SURE YOU ARE IN THE PROJECT DIR!_**

```sh
tsc -p .
```

### Running Compiled Source

Run the webserver by running

```sh
node out/src
```