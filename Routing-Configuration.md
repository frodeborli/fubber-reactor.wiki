# Routing Configuration

Routes in Fubber Reactor is declared by creating json files in the routes folder you configured in the config file. For every URL you want your application to respond to, a json file must created at the corresponding path in the routes folder.

For example, if you want your application server to handle the URL `http://localhost:1337/hello`, you must create a file `./routes/hello.json`. This file serves as a configuration file for the PHP class that will handle the request. The minimal json file you can create contains only the `class` property:

```json
{
    "class": "MyController"
}
```

By creating this simple json file and naming it `./routes/hello.json`, Fubber Reactor will at load time create a route from `/hello` that will be served by the `MyController::get($request, $response)` method. MyController will be instansiated with the configuration passed as the first argument to the `MyController::__construct($config)`-constructor.