I used **MVC (Model-View-Controller)** pattern 


# Structure
```
|-- config
`-- src
    |-- controllers
    |-- middleware
    |-- models
    |-- public
    |-- routes
    |   `-- v1
    |-- startup
    `-- tests
        |-- integration
        `-- unit
```

***

### Config
**All the configurations for different environments including environment variables** \
**Files:**
* **default.json** where the default configs across all of the environments stored
* **development.json** where the development stage configs stored
* **production.json** where the production/deployment stage configs stored
* **test.json** where the test stage configs stored
* **custom-environment-variables.json** where the environment variables stored for secret credentials 

