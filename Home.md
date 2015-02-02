# Fubber Reactor

Fubber Reactor is a powerful PHP application server based on the fantastic [React PHP Project](www.reactphp.org). It supports long running blocking PHP scripts through forking, as well as the asynchronous event model adopted by node.js. In other words; you get the best of both worlds!

## Configuring Fubber Reactor

The simplest way to configure Fubber Reactor is via [composer](getcomposer.org). Simply follow these steps:

1. Download and install composer (skip if you already have done this)

    `curl -sS https://getcomposer.org/installer | php`

2. Add Fubber Reactor as a dependency to your project

    `./composer.phar require fubber/reactor:dev-master`

3. Create a config file named fubber-reactor.json containing at least the following ([reference](Configuration-Reference)):

```json
{
    'app': {
        'root': './routes',
        'prefix': '/',
        'class': 'DefaultApp'
    },
    'http': {
        'host': 'localhost',
        'port': '1337'
    }
}
```

4. Start Fubber Reactor

    `./vendor/bin/fubber-reactor`

That's it! The default application should be available at the host and port you defined in the config file.