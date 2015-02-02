# Configuration Reference

The fubber-reactor.json file is a standard json file, that is parsed using the `json_decode()` PHP function.

| Configuration Directive | Sample Value | Explanation                                                     |
|-------------------------|--------------|-----------------------------------------------------------------|
| app *                   |              | Application Server Configuration                                |
| app.routes *            | `./routes`   | Path to the folder that contains the [routing definitions](Routing-Reference)        |
| app.prefix              | `/`          | URL prefix defining where you're application will be accessible |
| app.class *             | `DefaultApp` | Name of a class that extends the App class.                     |
| http                    |              | HTTP server configuration                                       |
| http.host *             | `localhost`  | Host name or IP-address of the application server               |
| host.port *             | 80           | Port number that the application server will bind to            |

The * symbol means that the configuration parameter is required.

The fubber-reactor.json configuration is accessible through the `Host::$config` variable and can be used by applications for custom settings if required.