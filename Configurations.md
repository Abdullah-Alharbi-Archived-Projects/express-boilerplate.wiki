Th new configuration system is amazing

1. scalable
2. uses by default environment variables
3. easy to learn & extend 


### The new configurations structure
in the root you will have `.env` file to configure everything within one place
```
|-- database.js # all database configurations even knex configurations are here
|-- eri.js # CLI related configurations
|-- index.js # basic loader
|-- logger.js # all winston configurations 
|-- middleware.js # middleware configurations cors, helmet, etc...
|-- server.js # express server configurations
`-- views.js # handlebars configurations
```

