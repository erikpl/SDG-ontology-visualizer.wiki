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

`login.ts` attempts to connect to the database using the `enapso-graphdb-client` using login credentials from the config file. A variable, `isLoggedIn`, is set to `True` if the login attempt succeeds.

Query executors ("getters and setters") that retrieve the correct and finalized query from `/queries` and executes them, returning the result. The majority of the files, whose file names start with either "bulk", "get" or "set" follow this general structure:

```
export default async (in_parameters...) : Promise<> => {
const query = getRelevantQuery(in_paramters);
return DB.query(query, {transform: 'toJSON'}).then((resp) => resp.records);
```

KPI mappings for the U4SSC goals as both a TypeScript array (`u4sscKpiMap.ts`) and a JSON file (`u4ssc_kpi_map.json`).

```
    │   └── queries
```

The files in this folder generate **SPARQL queries**, which are strings. This is done by parsing Each query and file name corresponds to a file in the root database directory (see above), which calls the query file with the corresponding name and executes said query. These files follow this general structure: 

```
export default (query_params ...) : string => {

const prefixString = parsePrefixesToQuery(PREFIXES.SDG, PREFIXES.SCHEMA, PREFIXES.RDFS); // From index

/* Setting additional variables needed for the query, such as dummy data, URIs, fullNodeName, insertStatements, dataseriesVariant. This is highly variable and it depends on the query. */

return '
    $(prefixString)
    hardcoded query string with needed $(variables) inserted';
}
```

    ├── gdc

    ├── routes

    │   └── middleware

    ├── tests

    │   └── gdcData

    ├── types

    │   └── innotrade__enapso-graphdb-client

    └── utils
