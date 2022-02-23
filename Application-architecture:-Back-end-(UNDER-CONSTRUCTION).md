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

```
└── src
```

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

```
    ├── database
```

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

```
    ├── routes
```

The core of the API, the mappings between function calls and the API endpoints, is contained in this folder. In general, each file, with the exception of `index.ts`, defines several functions within a certain "domain", and assigns these to an Express Router object with the correct HTTP request type, a unique endpoint, and certain callbacks (from the `middleware` folder). These Router objects are then exported so that they can be used by the Express server. For example: `router.post('/get', verifyDatabaseAccess, getGoalDistance);`.

In `index.ts`, **endpoints are assigned** to each corresponding file in the directory with calls on the following form: `router.use('/endpoint', filename);`.

`authorization.ts` takes care of functions related to **login, registration and security**. It sets up three routes:
* `/login` (POST), for user login
* `/add-user` (POST), for user registration
* `/check-token` (POST), for verifying the validity of the JWT token

`data.ts` takes care of **data insertion, retrieval, uploading and deletion**. It sets up the following routes:
* `/insert` (POST), to insert a single piece of data
* `/insert-bulk` (POST), to insert multiple pieces of data
* `/get` (POST), to retrieve a single piece of data (
* `/get-all-dataseries` (POST), to retrieve all data for a single municipality
  * ⚠️ Note that both of the "GET" requests are actually POST requests. This should be examined ⚠️
* `/upload` (POST), to add CSV to the database by uploading it. The library `multer` is used to handle the `multipart/form-data` related to the file uploading.
* `available-years/:municipality` (GET), to retrieve the available years for the specified municipality

`gdc.ts` sets up routes related to **goal distance calculation**. The following routes are set up:
* `/get` (POST), to get the goal distance to a single goal
* `/set-goal` (POST), to insert a single goal. ⚠️ This is currently handled in a *less than ideal way* ⚠️
* `/set-bulk-goals` (POST), to insert multiple goals
* `/upload` (POST), to insert multiple goals by uploading them as a CSV
* `/goals/:municipality` (GET), to get the goals applicable to the selected municipality
* `/correlated-kpis/:indicator` (GET), to get the KPIs which correlate with the selected indicator (**Revise, as I'm on thin ice with this one**)

`municipality.ts` is responsible for the API endpoints used for **getting information about municipalities**, finding **similarily sized municipalities**, and **adding municipalities** to the database. The following routes are set up:
* `/similar/:code`(GET), retrieves municipalities which are similar to the one referenced in the API call
* `/info/:code` (GET), returns information about the selected municipality
* `/all` (GET), returns a list of the codes of all the municipalities in the database
* `/add` (POST), adds a municipality to the database if it doesn't already exist. ⚠️ This is one of several examples of functions which are very inefficiently implemented. However, since this is a prototype, I would argue that we shouldn't focus on optimizing the unless strictly necessary ⚠️

`ontologies.ts` is where API endpoints related to **ontology display and exploration** are contained. Examples include discovering the **relations, contributions and annotations pertaining to a certain class** and **database search** using a regular expression. The following routes are set up:
* `/relations/:classId` (GET), returns all the **relations** belonging to the specified class
* `/subclasses/:classId` (GET), returns all the *subclasses* of the specified class
* `/annotations/:classId` (GET), returns all the **annotations** on the specified class
* `/sustainabilityGoals` (GET), returns all the **sustainability goals** from the ontology
* `/search` (GET), returns the **classes** which match the supplied **regex string**
* `/contributions/:classId` (GET), returns the **contributions** of the supplied class
* `/tradeoff/:classId` (GET), returns the **trade-offs** of the supplied class
* `/developmentarea/:classId` (GET), returns the **development areas** related to the supplied class
* `/subgoals/:classId` (GET), returns the **sub-goals** of the supplied class
* `/checkMunicipalityByCode` (GET), returns the **municipality triple** for the supplied municipality, if it exists. Otherwise ?. ⚠️ How is the municipality code supplied? There is no pattern matching in the URL ⚠️




    │   └── middleware

    ├── tests

    │   └── gdcData

    ├── types

    │   └── innotrade__enapso-graphdb-client

    └── utils
