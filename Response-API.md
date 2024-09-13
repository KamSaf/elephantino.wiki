## Overview

Response class offers methods for sending responses to the client.

## Response::json(mixed $body, int $code = 200)

        fn() => Response::json([body: 'message' => 'Hello from the router!'], code: 200)

In the example above application will send JSON response with a ```200``` response code. The code parameter is **optional**, its default value is ```200```.

## Response::error($string $message int $code = 500)

        fn() => Response::error('Something went wrong!', code: 500)

In the example above application will send JSON response with a ```500``` response code and the passed ```$message``` in the body. The code parameter is **optional**, its default value is ```500```.