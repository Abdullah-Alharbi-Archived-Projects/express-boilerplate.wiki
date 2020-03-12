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

### `config`
**All the configurations for different environments including environment variables** \
**Files:**
* **default.json** where the default configs across all of the environments stored
* **development.json** where the development stage configs stored
* **production.json** where the production/deployment stage configs stored
* **test.json** where the test stage configs stored
* **custom-environment-variables.json** where the environment variables stored for secret credentials 
---
### `src`
**where you'll be working most of the time**
---
### `src/controllers`
**where all the controllers should be** \
**naming convention: `<name>.controller.js`** 
---
### `src/middleware`
**where all the custom middlewares should be** \
**naming convention: `<name>.middleware.js`** 
---
### `src/models`
**where all the models for the database should be** \
**naming convention: `<name>.model.js`** 
---
### `src/public`
**where all the static files such as images, pdf, etc... should be and anyone can access this folder by navigating to** \
**`http:localhost:8000/public/<file_name>`**
---
### `src/routes`
**where all the routes versions should be**
---
### `src/startup`
**the initial files that responsible for running the app** \
**Global configs for express, middlewares, etc...**
---
### `src/tests`
* **`src/tests/integration` where all the tests that use external resources such as reading from database, I/O operations should be**
* **`src/tests/unit` where all the tests that don't use external resources should be**
---
### `app.js`
**the initial file that run startup files**
---
### `.eslintrc.json`
**eslint configurations by default it uses airbnb-base && windows linebreak style**