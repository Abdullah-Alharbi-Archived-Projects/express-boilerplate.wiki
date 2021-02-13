the new routing system is easy to use and powerful

each route should export this simple object:
```
module.exports = {
    '<VERB> <PATH>': '<CONTROLLER>.<METHID>',
};
```


## example:

```
// src/routes/ssr/home.route.js
module.exports = {
    'GET /': 'home.index',
};
```
this will do the following:
- load the `home` controller
- if the method exists it will add new route to express like `app.get('/', home.index);`

## add prefix for all routes
look at the following route object:
```
module.exports = {
    'GET /users/': 'users.index',
    'GET /users/create': 'users.create',
    'POST /users/': 'users.store',
};
```

notice how `/users` is duplicated over all the routes there's a helper property called `prefix` now look at how we can use it:
```
module.exports = {
    prefix: '/users',
    'GET /': 'users.index',
    'GET /create': 'users.create',
    'POST /': 'users.store',
};
```
now all the routes in this should be prefixed with `/users`
note: `/create` will be now `/users/create`


## dealing with argumments
can i use `/:id` with this ? the short answer is **YES**
example:
```
module.exports = {
    prefix: '/users',
    'GET /': 'users.index',
    'GET /create': 'users.create',
    'GET /profile/:id': 'users.profile',
    'GET /search/:year/:month/:day': 'users.profile',
    'POST /': 'users.store',
};
```

## Defaults 
there are two defaults in the new routing system `GET` and `index`

you can do the following in `GET` requests by default the system will set this as `GET`

```
module.exports = {
    '/': 'home.index',
}
```

you can also drop `index` and the final result will be
```
module.exports = {
    '/': 'home', // the routing system will handle this by setting this as GET and the method `index`
}
```