# Akvo Flow API

In order to enable third party applications to access the data gathered by Akvo Flow we expose a simple **read only** HTTP API.

## Authentication

Before an application can communicate with the Akvo Flow API proper credentials are needed. The credentials consists of a pair of keys: one secret key and one access key. It is important to keep the secret key private, otherwise unauthorized access to the FLOW instance is a possibility. The credentials can created by a user with 'Admin' role in the FLOW dashboard.

Authentication with the server is handled via [HMAC](http://en.wikipedia.org/wiki/Hash-based_message_authentication_code). A similar approach to authentication is used by [Amazon Web Services](http://docs.aws.amazon.com/AmazonS3/latest/dev/RESTAuthentication.html). The idea of HMAC authentication is that the client computes a signature based on the HTTP request with the secret key. The server can access the secret key given an access key and can therefore calculate a signature the same way as the client did. If the resulting signature is the same as the one which was sent by the client the server can be certain of the origin of the request and the client is assumed to be authenticated. 

Three parts are needed to compute the signature:
 
* The HTTP method, which will always be `GET` in our case as we currently only support reading.
* The [epoch time](http://en.wikipedia.org/wiki/Unix_time) of the request
* The resource that the application wants to access prefixed with "`/api/v1`" and **excluding any query parameters**.

As an example, suppose you want to access the resource `/surveys`, the string to sign will be 

    GET
    1408619129
    /api/v1/surveys

The HTTP request itself must contain two headers:

* `Date: <epoch-time>`
* `Authentication: <access-key>:<signature>`

Examples of how to authenticate with the API are available in several programming languages at https://github.com/akvo/akvo-flow-api-examples.

## Available resources

The following resources are available:

* [`/survey_groups`](https://github.com/akvo/akvo-flow/wiki/Retrieving-survey-groups)
* [`/surveys`](https://github.com/akvo/akvo-flow/wiki/Retrieving-surveys)
* [`/question_groups`](https://github.com/akvo/akvo-flow/wiki/Retrieving-question-groups)
* [`/questions`](https://github.com/akvo/akvo-flow/wiki/Retrieving-survey-questions)
* [`/question_answers`](https://github.com/akvo/akvo-flow/wiki/Retrieving-survey-answers)
* [`/survey_assignments`](https://github.com/akvo/akvo-flow/wiki/Retrieving-survey-assignments)
* [`/surveyed_locales`](https://github.com/akvo/akvo-flow/wiki/Retrieving-surveyed-locales)
* [`/survey_instances`](https://github.com/akvo/akvo-flow/wiki/Retrieving-survey-instances)
* [`/device_groups`](https://github.com/akvo/akvo-flow/wiki/Retrieving-device-groups)
* [`/devices`](https://github.com/akvo/akvo-flow/wiki/Retrieving-devices)

For version 1 of the API the resource must be prefixed with `/api/v1`. A request for all devices would consist of a GET request (with the correct authentication headers) to

    https://<flow-instance>/api/v1/devices
## Examples
You can find all the examples in the [Flow API Examples repository](https://github.com/akvo/akvo-flow-api-examples).
  
