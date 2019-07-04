## Overview
When beginning development on the PLUTO application, you'll likely want to develop and test the application locally. Unless told otherwise PLUTO will always try to connect to deepmarket's servers and thus may not be what you want or need to test locally.

However, following the steps below you can set up your local development environment to run deepmarkets server software locally, thus allowing for increased local development productivity.

## Getting Started

### 1. Download the [api](https://github.com/deepmarket/api.git) locally:

```bash
git clone https://github.com/deepmarket/api.git
```
This will clone the api into a folder appropriately name `api`.

### 2. Install the api's dependencies via npm:

```bash
# Ensure you're in the api directory!
npm install 
```

### 3. Install mongodb (if you don't have)

You have two options here:

* **option 1:** Install mongodb on your local machine.

   ###### To install mongodb locally, head over to the [mongo](https://docs.mongodb.com/manual/tutorial/#installation) installation guide and follow the steps there to get set up properly.

* **option 2:** Run mongodb in a docker container - preferred method.

   ###### Please ensure that `docker` or `docker-compose` has been installed. Installation instruction can be found [here](https://docs.docker.com/compose/install/).

Regardless of which method you use, you'll need to create a directory for mongo to write to (well, as long as you want your data to persist). This is typically `/data/db` and so you'll want to create that and ensure that mongo has write permissions to it.

```bash
# Make sure to run these commands with sudo if you're not in an admin/root shell

mkdir -p /data/db

chown -R `id -un` /data/db
```

### 4. Start service

If you use **option 1**, you should start the api by running:

```bash
node app.js
```

If you use **option 2** to run mongodb in a container, use the [`docker-compose.yml`](https://github.com/deepmarket/api/blob/develop/docker-compose.yml) file and take the following steps:

1. Start up docker. If you use Docker Desktop, just launch the application.

2. Start up docker service.
```bash
docker-compose up --build
```

This should provide a sufficient interface for the api to interact with .

You should see it print some basic diagnostic information to `stdout` which will give you an indication of whether the operation was successful or not.

---

If everything looks good you should now be able to navigate to [localhost](http://localhost:8080) and see that the api is online.