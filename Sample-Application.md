Assuming you've successfully installed Fubber Reactor in a working folder and started the server, please follow these steps to create your first application:

1. Create a folder to place your class files and routes.

    ```sh
    > mkdir classes
    > mkdir routes
    ```

2. Add the class folder to the composer autoloader by editing the `composer.json` file. Add the following section:
    ```json
    "autoload": {
        "psr-4": {
            "": "classes/"
        }
    }
    ```
3. Make sure that composer regenerates it's autoload file. This is required for the server to be able to find your HelloWorld application.

    `> ./composer.phar update`

4. Test run your application:

    ```sh
    > ./vendor/bin/fubber-reactor
    Fubber Reactor Starting: [file monitor][server]
    NOTICE: Listening to localhost:1337
    Starting Host Loop
    ```

5. Navigate your browser to `http://localhost:1337/` ([not working?](Host)) and you should see very basic error page.

6. Let's create our first page in the application server, by creating a file named `classes/CounterController.php` with the following contents:

    ```php
    <?php
    class CounterController extends \Fubber\Reactor\Controller {
        protected $hits = 1;

        public function get($request, $response) {
            $response->writeHead(200, array('Content-Type'=>'text/plain; charset=utf-8'));
            $response->end($this->hits++);
        }
    }
    ```

7. We now need to "mount" this controller by adding a route in the routes/ folder. Create a file named `routes/hits.json` with the following contents:

    ```json
    {
        "class": "CounterController"
    }
    ```

8. Start your application server (see step 4) and navigate to `http://localhost:1337/hits` ([not working?](Host)) . The page should display the number 1, and for every request to that page, you should see that the number increases by one.