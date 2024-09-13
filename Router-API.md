## Router API

In the wiki Home page and project README.md you can see an example of really simple app using only App and Response classes. While you
can put all your endpoints into single App class object you would probably want to split them into routers. To do that Elephantino
offers Router class, which allows you to create endpoints just like App class instance.

## Usage example

To use it create new Router class instance and then add all your endpoints with its get(), post() etc. methods:

        <?php

        use Elephantino\Core\App;
        use Elephantino\Core\Router;
        use Elephantino\Http\Response;

        $app = new App();
        $router = new Router();

        $router->get(
            "/hello",
            fn() => Response::json(['message' => 'Hello from the router!'])
        );

        $app->include('my_router', $router);
        $app->run();


After you create your endpoints call include() method on the App object and pass the url key and Router object. The key is used to differentiate included routers when resolving the endpoint address and also serves as the first segment of routers endpoints URLs, for example in the app code above the created endpoints URL address would be ```/my_router/hello```.