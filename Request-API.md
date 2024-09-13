## Overview

Request class offers methods for retrieving URL params and request body data.

## Request::getParams()

This function simply returns URL parameters, marked with ```:``` when defining endpoint address, as an associative array.

## Passing Request object to endpoint callable

To access request data add ```Request $req``` parameter to the endpoint callback:

        ...

        use Elephantino\Http\Request;

        ...

        $app->get('/endpoint/:id', fn(Request $req) => Response::json(['message' => $req->getParams()]));