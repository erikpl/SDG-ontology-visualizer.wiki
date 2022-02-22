```
.
```

Here, in the back-end root directory, we find:
* Configuration files
  * `package.json`, which configures the Node.js project
  * `.eslintrc.js`, which configures linting with `ESLint`
  * `.prettierrc.js`, which configures code formatting with `Prettier`
* Documentation (`ReadMe.md` and `api.guide.md`)
* Docker file (`api.Dockerfile`) and Docker Compose files (`docker-compose-backend.yml`and `docker-compose-db.yml`)

├── database

│   ├── conf

│   └── ontology

└── src

Within the `src` directory and its sub-directories, we find the code that sets up **routing**, **query generation**, **database interfacing**, **authorization**, **CSV parsing** and **goal distance calculation**, as well as **type definitions** and **unit tests**. In other words, the entire back-end except the database itself.

The main item of interest in the `src` directory is the `index.ts`, which serves as the **entry point** for this portion of the back-end. This file 
* **Initializes `Express`**
  * Configures it to **use CORS** and **bodyParser** 
    * ⚠️ bodyParser is now **deprecated** and included by default in Express. Remove ASAP ⚠️
  * Sets up the **API endpoint** root, `/api`
* Starts up the server and makes it **listen** to the chosen PORT. The default value for **PORT is 3001**.

It also contains the `config.ts` file, which configures `dotenv`, sets the `PORT` constant and sets constants related to `GraphDB` usage.

    ├── auth

    ├── common

    ├── database

`index.ts` sets up prefixes and `EnapsoGraphDBClient` constructors initialized with the correct prefixes.

`login.ts` login to the database …

Query executors ("getters and setters") that retrieve the correct and finalized query from `/queries` and executes them, returning the result.

U4SSC maps

    │   └── queries

Query generation…

    ├── gdc

    ├── routes

    │   └── middleware

    ├── tests

    │   └── gdcData

    ├── types

    │   └── innotrade__enapso-graphdb-client

    └── utils
