## Overview

App class provides methods for creating endpoints and starting the application.

## Creating endpoints

Adding endpoints to Elephantino based app is simple, create an App object and call the function coresponding to the method you want to your endpoint to handle

        $app->get("/get", fn() => Response::json(['message' => 'Hello']));

        $app->post("/post", fn() => Response::json(['message' => 'Hello']));

URL parameters are defined by inserting ```:``` character before its name, like ```/api/posts/:id```. They can later be retrieved through Request object.

## Running app

To run the application simply call run() function on your App instance. Passing ```true``` boolean flag to the method enables app debug mode, which results in sending error messages to the client (this mode is disabled by default). 

        $app->run(debug: true);
