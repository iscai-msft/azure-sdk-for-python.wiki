# Python Low-Level Client

## Code Snippets

If you want to jump straight to sample code, go see our [examples](#examples). In the following sections, we break down each section in the example code.

## What is a Low-Level Client

Our low-level clients provide simple, reliable connection to raw HTTP for previews and advanced usage. We provide caller `send_request` on the client to send requests to the service.
Calls through this method fully harness the power of `azure-core` and [`azure-identity`][azure_identity_docs]. We provide both synchronous and asynchronous low-level clients.

The basic structure of calls with low-level clients is:

1. [Initialize your client](#1-initialize-your-client "Initialize Your Client")
2. [Create a request](#2-create-a-request "Create a Request")
3. [Send the request](#3-send-the-request "Send the Request")
4. [Handle the response](#4-handle-the-response "Handle the Response")

We will go into each step in the following sections

## 1. Initialize Your Client

First you import your client from the namespace of your package. For example, let's say your namespace is `azure.pets` and your client's name
is `PetsClient`. Your import would look like

```python
from azure.pets import PetsClient
```

Most clients require authenticating through their `credential` parameter. Depending on what authentication support your library is using, you can either [authenticate-with-aad](#authenticating-with-aad) or [authenticate with an `AzureKeyCredential`](#authenticating-with-azurekeycredential).

Additionally, most of our clients accept an `endpoint` parameter at initialization, usually a link to your own resource.

### Authenticating with AAD

Depending on your library, our clients support authenticating with an [Azure Active Directory (AAD) token credential][aad_authentication]. We always recommend
using a [credential type][identity_credentials] obtained from the [`azure-identity`][azure_identity_docs] library for AAD authentication. For this example,
we use the most common [`DefaultAzureCredential`][default_azure_credential].

As an installation note, the [`azure-identity`][azure_identity_docs] library is not a dependency of this library. Please pip install [`azure-identity`][azure_identity_pip]
before using [AAD authentication][aad_authentication]

```bash
pip install azure-identity
```

The following code snippet shows you how to authenticate with a [`DefaultAzureCredential`][default_azure_credential].

```python
from azure.identity import DefaultAzureCredential
from azure.pets import PetsClient

client = PetsClient(
    endpoint="https://myPets",
    credential=DefaultAzureCredential()
)
```

### Authenticating with [`AzureKeyCredential`][azure_key_credential]

Some libraries support authenticating with an [`AzureKeyCredential`][azure_key_credential]. The following code snippet shows you how to authenticate with an
[`AzureKeyCredential`][azure_key_credential]

```python
from azure.core.credentials import AzureKeyCredential
from azure.pets import PetsClient

credential: str = "myCredential"
client = PetsClient(
    endpoint="https://myPets",
    credential=AzureKeyCredential(credential)
)
```

## 2. Create a Request

Next, you need to create the request you want to be sent to the service.

You have two options here: [create the `HttpRequest` fully by yourself](#create-your-own-httprequest), or [enlist the help of our request preparers](#use-our-request-preparers).

When creating your [`HttpRequest`][azure_core_http_request], always refer to your service's REST API docs to see what they should look like.

### Create Your Own [`HttpRequest`][azure_core_http_request]

Creating an [`HttpRequest`][azure_core_http_request] by yourself offers you the most flexibility, and is always a great fallback option.

One thing to note for the `url` you pass to your request: it can either by absolute, or you can pass in a relative url.
Relative urls will be relative to the `endpoint` parameter you pass your client.

Below is a code
example for how to create an [`HttpRequest`][azure_core_http_request]. Here we `POST` a `json` body to a service's `3.0` endpoint.

```python
from azure.core.protocol import HttpRequest

# Can use any of the following urls, the request will end up the same
# Relative urls are relative to the `endpoint` param you pass your client

absolute_url = "https://myPets/cutePets"
relative_url = "/cutePets"

request = HttpRequest("POST", relative_url,
    json={
        "pets": [
            {
                "name": "Fido",
                "age": 42,
                "favoriteFood": "meat"
            },
            {
                "name": "Bessie",
                "age": 1,
                "favoriteFood": "fish"
            }
        ]
    },
    params={"api-version": "v3.0"}
)
```

### Use our Request Preparers

We also offer request preparers to help you create requests for each of the documented endpoints. These preparers are included in the `protocol` folder of our libraries. With the request preparers, we handle things like
the URL path and formatting query and header parameters. We also provide better intellisense, so you know just what to pass to our preparers.

API versions are an important part of our request preparers, so they are always tied to our request preparers. With different API versions,
the arguments to your method calls may also change, so please be aware of this behavior.

We allow two ways to assert the API version you would like when using our request preparers. You can see our following code snippets and choose which one works best for you.

Let's make the same call as in the [previous example](#create-your-own-httprequest "Create Your Own `HttpRequest`").

1. Directly import the API version of the request preparers you want to use

   ```python
   from azure.pets.protocol.v3_0 import prepare_cute_pets
   from azure.core.protocol import HttpRequest

   request: HttpRequest = prepare_cute_pets(
       body={
           "pets": [
               {
                   "name": "Fido",
                   "age": 42,
                   "favoriteFood": "meat"
               },
               {
                   "name": "Bessie",
                   "age": 1,
                   "favoriteFood": "fish"
               }
           ]
       },
   )
   ```

2. Import our multi-API request preparers, and pass the API version through the kwarg `api_version`

   ```python
   from azure.pets.protocol import prepare_cute_pets
   from azure.core.protocol import HttpRequest

   request: HttpRequest = prepare_cute_pets(
       body={
           "pets": [
               {
                   "name": "Fido",
                   "age": 42,
                   "favoriteFood": "meat"
               },
               {
                   "name": "Bessie",
                   "age": 1,
                   "favoriteFood": "fish"
               }
           ]
       },
       api_version="v3.0",
   )
   ```

## 3. Send the Request

Now, we pass this request to your client's `send_request` method.

```python
from azure.pets import PetsClient
from azure.core.protocol import HttpResponse

# Create your request. See above examples for how to.

response: HttpResponse = client.send_request(request)
```

## 4. Handle the Response

Our `send_request` call returns an [`HttpResponse`][azure_core_http_response].

### Error handling

The response you get back from `send_request` will not automatically raise if your response is an error.
If you wish to raise an error if your response is bad, call [`.raise_for_status()`][azure_core_raise_for_status] on your returned
response. This will raise an [exception defined in `azure-core`][azure_core_exceptions] if the response is bad.
Otherwise, nothing will happen. To get the full error response body, look at the string representation of your error.

### JSON response

If the response you get back should be a `json` object, you can call `.json()` on your response
to get it `json`-deserialized.

Putting this all together, see our code snippets for how you can deal with your response object

```python

response: HttpResponse = client.send_request(request)

try:

    response.raise_for_status()  # raises an error if your response is not good

    json_response = response.json()  # get your response as a json object

    # Now play with your JSON response!

except HttpResponseError as e:
    print(str(e))
```

### Stream Downloading

We also offer a way to stream downloading using context managers. To stream,
you have to pass `stream_response=True` to your `send_request` call and context
manage the resultant stream to avoid unclosed sockets and memory leaks.

```python
# iterate over the chunks in your stream
try:
    with client.send_request(request, stream_response=True) as response:
    response.raise_for_status()
    bytes = [d for d in response.iter_bytes()]
except HttpResponseError as e:
    print(str(e))
```

## Async Clients

All of our low-level client libraries also include async clients. A lot of the code you write using sync and async clients will be the same
(i.e. request preparation is completely sansio, so this portion of your code will look the same). This section will only include example code
for the sections that are different

### Initializing Your Async Client

Initializing and authenticating an async client is largely the same as doing so for [a sync client](#1-initialize-your-client "Initialize Your Client"),
what changes is the import location. Async clients reside
in the `aio` folder of the namespace.

Authenticating with [Azure Active Directory (AAD) token credential][aad_authentication] also differs,
as you will have to use the async version of each credential.

Below, we create an async client and authenticate with async [`DefaultAzureCredential`][default_azure_credential]

```python
from azure.identity.aio import DefaultAzureCredential
from azure.pets.aio import PetsClient


client = PetsClient(
    endpoint="https://myPets",
    credential=DefaultAzureCredential()
)
```

Make sure to close your clients and credentials after using to avoid unclosed client sessions!

### Async send_request

As you are making an async network call, you need to await the response of `.send_request()`.

```python
from azure.pets.aio import PetsClient
from azure.core.protocol import AsyncHttpResponse

# Create your request. See above examples for how to.

response: AsyncHttpResponse = await client.send_request(request)
```

### Async Response Handling

The main difference between [sync](#4-handle-the-response "Handle the Response") and async response handling is
the need to first load the whole response so following sync methods can access the response's body. Additionally,
the async call returns asynchronous response [`AsyncHttpResponse`][azure_core_async_http_response] instead.

```python

response: AsyncHttpResponse = await client.send_request(request)

try:
    response.raise_for_status()  # raises an error if your response is not good

    await response.load_body()  # loads the memory into the body, so the following sync methods can access it

    json_response = response.json()  # get your response as a json object

    # Now play with your JSON response!

except HttpResponseError as e:
    print(str(e))
```

### Async Stream Downloading

Async stream downloading differs from [sync stream downloading](#stream-downloading), as users have to
use async context management and iteration to accommodate network calls.

```python
# iterate over the chunks in your stream
async with client.send_request(request) as response:
  bytes = [d async for d in response.iter_bytes()]
```

## Examples

See our code examples for the full end-to-end scenario of our low-level client using both
[raw requests](#using-raw-requests) and [our request preparers](#using-our-request-preparers).

### Using Raw Requests

```python
from azure.core.credentials import AzureKeyCredential
from azure.pets import PetsClient
from azure.core.protocol import HttpRequest, HttpResponse
from azure.core.exceptions import HttpResponseError

credential: str = "myCredential"
client = PetsClient(
    endpoint="https://myPets",
    credential=AzureKeyCredential(credential)
)

request = HttpRequest("POST", "/cutePets",
    json={
        "pets": [
            {
                "name": "Fido",
                "age": 42,
                "favoriteFood": "meat"
            },
            {
                "name": "Bessie",
                "age": 1,
                "favoriteFood": "fish"
            }
        ]
    },
    params={"api-version": "v3.0"}
)

response: HttpResponse = client.send_request(request)

try:
    response.raise_for_status()
    json_response = response.json()
    # Play with your response!
except HttpResponseError:
    print(str(e))
```

### Using Our Request Preparers

```python
from azure.core.credentials import AzureKeyCredential
from azure.pets import PetsClient
from azure.pets.protocol import prepare_cute_pets
from azure.core.protocol import HttpRequest, HttpResponse
from azure.core.exceptions import HttpResponseError

credential: str = "myCredential"
client = PetsClient(
    endpoint="https://myPets",
    credential=AzureKeyCredential(credential)
)

request: HttpRequest = prepare_cute_pets(
    body={
        "pets": [
            {
                "name": "Fido",
                "age": 42,
                "favoriteFood": "meat"
            },
            {
                "name": "Bessie",
                "age": 1,
                "favoriteFood": "fish"
            }
        ]
    },
    api_version="v3.0",
)

response: HttpResponse = client.send_request(request)

try:
    response.raise_for_status()
    json_response = response.json()
    # Play with your response!
except HttpResponseError:
    print(str(e))
```

## Troubleshooting

### Errors

All errors thrown by `.raise_for_error()` are [exceptions defined in `azure-core`][azure_core_exceptions].

### Logging

Our low-level clients also have logging support. They use the standard
[logging][python_logging] library for logging.
Basic information about HTTP sessions (URLs, headers, etc.) is logged at INFO
level.

Detailed DEBUG level logging, including request/response bodies and un-redacted
headers, can be enabled on a client with the `logging_enable` keyword argument.

```python
from azure.identity import DefaultAzureCredential
from azure.pets import PetsClient

client = PetsClient(
    endpoint="https://myPets",
    credential=DefaultAzureCredential(),
    logging_enable=True
)
```

<!-- LINKS -->

[azure_core_docs]: https://docs.microsoft.com/python/api/overview/azure/core-readme?view=azure-python
[azure_identity_docs]: https://docs.microsoft.com/python/api/overview/azure/identity-readme?view=azure-python
[http_response]: https://docs.microsoft.com/python/api/azure-core/azure.core.pipeline.transport.httpresponse?view=azure-python
[azure_identity_pip]: https://pypi.org/project/azure-identity/
[aad_authentication]: https://docs.microsoft.com/azure/cognitive-services/authentication?tabs=powershell#authenticate-with-an-authentication-token
[identity_credentials]: https://github.com/Azure/azure-sdk-for-python/tree/master/sdk/identity/azure-identity#credentials
[default_azure_credential]: https://docs.microsoft.com/python/api/azure-identity/azure.identity.defaultazurecredential?view=azure-python
[azure_key_credential]: https://docs.microsoft.com/python/api/azure-core/azure.core.credentials.azurekeycredential?view=azure-python
[bearer_token_credential_policy]: https://docs.microsoft.com/python/api/azure-core/azure.core.pipeline.policies.bearertokencredentialpolicy?view=azure-python
[azure_key_credential_policy]: https://docs.microsoft.com/python/api/azure-core/azure.core.pipeline.policies.azurekeycredentialpolicy?view=azure-python
[azure_core_exceptions]: https://docs.microsoft.com/python/api/azure-core/azure.core.exceptions?view=azure-python
[azure_core_http_request]: https://docsupport.blob.core.windows.net/$web/azure-core/azure.core.html#azure.core.protocol.HttpRequest
[azure_core_http_response]: https://docsupport.blob.core.windows.net/$web/azure-core/azure.core.html#azure.core.protocol.HttpResponse
[azure_core_async_http_response]: https://docsupport.blob.core.windows.net/$web/azure-core/azure.core.html#azure.core.protocol.AsyncHttpResponse
[azure_core_raise_for_status]: https://docsupport.blob.core.windows.net/$web/azure-core/azure.core.html#azure.core.protocol.HttpResponse.raise_for_status
[python_logging]: https://docs.python.org/3.5/library/logging.html
[code_of_conduct]: https://opensource.microsoft.com/codeofconduct/
[coc_faq]: https://opensource.microsoft.com/codeofconduct/faq/
[coc_contact]: mailto:opencode@microsoft.com
