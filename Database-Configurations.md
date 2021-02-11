the new configurations system allow you to override or add your own database configurations


```
// src/config/database.js

// all database configurations are here
// even knex configurations 
// each environment can have it's own configurations

// you can also create a shared object like so [check line 16]
const shared = {
    client: "mysql",
    migrations: {
        database: "migrations", // this is the migration table name
        directory: "src/database/migrations",
    },
};

module.exports = {
    
    development: {
        // then use spread operator to add all shared configurations across all environments
        ...shared,
        debug: true, // this should only be enabled in development

        connection: {
            host: 'localhost',
            user: 'root',
            password: '',
            database: '',
        },

        // you can override shared object
        // for example change database to postgreSQL
        client: "pg",
    },


    stage: {
        ...shared,

        connection: {
            host: 'localhost',
            user: 'root',
            password: '',
            database: '',
        },

    },


    production: {
        ...shared,

        connection: {
            host: 'localhost',
            user: 'root',
            password: '',
            database: '',
        },

    },


    test: {
        ...shared,

        connection: {
            host: 'localhost',
            user: 'root',
            password: '',
            database: '',
        },

    },
};
```


## Knex configurations
[knex configurations](http://knexjs.org/#Installation-client)


## Supported databases
[Knex supported databases](http://knexjs.org/#Installation-node)
