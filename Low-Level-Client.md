# Python Low-Level Client

## What is a Low-Level Client

Our low level clients provide simple, reliable connection to raw HTTP for previews and advanced usage. We provide caller `send_request` on the client to send requests to the service.
Calls through this method fully harness the power of `azure-core` and [`azure-identity`][azure_identity_docs].

The basic structure of calls with low level clients is:

1. [Initialize your client](#1-initialize-your-client "Initialize Your Client")
2. [Create a request](#2-create-a-request "Create a Request")
3. [Send the request](#3-send-the-request "Send the Request")
4. [Handle the response](#4-handle-the-response "Handle the Response")

We will go into each step in the following sections

### 1. Initialize Your Client

First you import your client from the namespace of your package. For example, let's say your namespace is `azure.pets` and your client's name
is `PetsClient`. Your import would look like

```python
from azure.pets import PetsClient
```

Most clients require authenticating through their `credential` parameter. Depending on what authentication support your library is using, you can either [authenticate-with-aad](#authenticating-with-aad) or [authenticate with an `AzureKeyCredential`](#authenticating-with-azurekeycredential)

#### Authenticating with AAD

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

client = PetsClient(credential=DefaultAzureCredential())
```

#### Authenticating with [`AzureKeyCredential`][azure_key_credential]

Some libraries support authenticating with an [`AzureKeyCredential`][azure_key_credential]. The following code snippet shows you how to authenticate with an
[`AzureKeyCredential`][azure_key_credential]

```python
from azure.core.credentials import AzureKeyCredential
from azure.pets import PetsClient

credential: str = "myCredential"
client = PetsClient(credential=AzureKeyCredential(credential))
```

#### Logging

Our low-level clients also have logging support. They use the standard
[logging][python_logging] library for logging.
Basic information about HTTP sessions (URLs, headers, etc.) is logged at INFO
level.

Detailed DEBUG level logging, including request/response bodies and unredacted
headers, can be enabled on a client with the `logging_enable` keyword argument.

```python
from azure.identity import DefaultAzureCredential
from azure.pets import PetsClient

client = PetsClient(
    credential=DefaultAzureCredential(),
    logging_enable=True
)
```

### 2. Create a Request

Next, you need to create the request you want to be sent to the service.

You have two options here: create the `HttpRequest` fully by yourself, or enlist the help of our request preparers.

When creating your `HttpRequest`, always refer to your service's REST API docs to see what they should look like.

#### Create Your Own `HttpRequest`

Creating an `HttpRequest` by yourself offers you the most flexibility, and is always a great fallback option. 

Below is a code
example for how to create an `HttpRequest`. Here we `POST` a `json` body to a service's `3.0` endpoint.

```python
from azure.core.pipeline.transport import HttpRequest

request = HttpRequest("POST", "https://myPets/v3.0/cutePets",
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
    }
)

# now we format the query parameters
request.format_parameters(
    {
        "petOwnerName": "azure",
    }
)
```

#### Use our Request Preparers

We also offer request preparers to help you create requests for each of the documented endpoints. These preparers are included in the `protocol` folder of our libraries. With the request preparers, we handle things like
the URL path and formatting query and header parameters. We also provide better intellisense, so you know just what to pass to our preparers.

Let's make the same call as in the [previous example](#create-your-own-httprequest "Create Your Own `HttpRequest`").

```python
from azure.pets.protocol import PetsPreparers
from azure.core.pipeline.transport import HttpRequest

request: HttpRequest = PetsPreparers.prepare_cute_pets(
    api_version="v3.0",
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
    pet_owner_name="azure",
)
```

### 3. Send the Request

Now, we pass this request to your client's `send_request` method.

```python
from azure.pets import PetsClient
from azure.core.pipeline.transport import HttpResponse

# Create your request. See above examples for how to.

response: HttpResponse = client.send_request(request)
```

### 4. Handle the Response

Our `send_request` call returns an `HttpResponse`.

#### Error handling

The response you get back from `send_request` will not automatically raise if your response is an error.
If you wish to raise an error if your response is bad, call `.raise_for_status()` on your returned
response. This will raise an [exception defined in `azure-core`][azure_core_exceptions] if the response is bad.
Otherwise, nothing will happen.


#### JSON response

If the response you get back should be a `json` object, you can call `.json()` on your response
to get it `json`-deserialized.


Putting this all together, dealing with your response object can look like

```python

response: HttpResponse = client.send_request(request)

response.raise_for_status()  # raises an error if your response is not good

json_response = response.json()  # get your response as a json object

# Now play with your JSON response!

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

[python_logging]: https://docs.python.org/3.5/library/logging.html
[code_of_conduct]: https://opensource.microsoft.com/codeofconduct/
[coc_faq]: https://opensource.microsoft.com/codeofconduct/faq/
[coc_contact]: mailto:opencode@microsoft.com
