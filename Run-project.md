## Clone project
First clone the project from github
```bash
git clone https://github.com/erikpl/SDG-ontology-visualizer.git
```

## Build-tools

The project dependencies should be installed and managed using [yarn](https://yarnpkg.com/).

To install yarn first check your node version: `node -v`
Yarn comes packaged with node versions >= 16.10 in the `corepack` binary, and only requires being enabled.

### Enable yarn / corepack

If your node version is >= 16.10 you can enable yarn with
```bash
corepack enable
```

You should now be able to check the yarn version with
```bash
yarn -v
```

### Older node version
If your node version is older than 16.10 you can either update node and enable corepack with the above step (recommended) or install corepack manually.¨

Install corepack manually using npm
```bash
npm i -g corepack
```

Check that installation worked with
```bash
yarn -v
```

### Install node
If you don't have node installed on your system, download and install it first then perform the first step above.

[Follow this guide to install](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

## Define environment variables
It is now time to configure environment variables.

### Frontend variables
In the frontend folder, copy the `.env.example` file and rename it `.env`
This file only needs to contain the URL for the backend API, and should not need to be changed from the default if you're running the backend locally
```env
REACT_APP_BACKEND_URL=http://localhost:3001/api
```

### Backend variables
The backend variables required to run is the config for the graphdb database.
In the backend folder copy `.env.example` to `.env` and fill in the following. Fill in the password from slack
```env
GRAPHDB_BASE_URL=https://graphdb.ellefsen.dev
GRAPHDB_REPOSITORY=sdgdb
GRAPHDB_USERNAME=user
GRAPHDB_PASSWORD=<see password on slack>
```

If instead you prefer to run graphdb locally (faster queries), fill in the options from that installation

## Install dependencies

When yarn is enabled and the environment is set up it is time to install the dependencies.
First navigate to the directory where the project is cloned
```bash
cd path/to/project
```
Then enter the folder to run
```bash
cd frontend
# or
cd backend
```

Now simply run yarn to install the necessary dependencies
```bash
yarn
```

## Start development server

When the dependencies are installed for the project, the dev server can be started by running
```bash
yarn start
```
in the folder you installed the dependencies


## TL;DR
Check node version
```bash
node -v
```
If >= 16.10
```bash
corepack enable
```
Otherwise 
```bash
npm i -g corepack
```

Clone project
```bash
git clone https://github.com/erikpl/SDG-ontology-visualizer.git
```

### MacOS & Linux
#### Frontend
```bash
# enter folder
cd SDG-ontology-visualizer/frontend

# copy .env file
cp .env.example .env

# install and run
yarn && yarn start
```

#### Backend
```bash
# enter folder
cd SDG-ontology-visualizer/backend

# copy env file
cp .env.example .env

# REMEMBER: Add graphdb config to .env before running
# Install and run
yarn && yarn start
```

### Windows
Same steps as MacOS & linux, but replace `cp` with `copy`