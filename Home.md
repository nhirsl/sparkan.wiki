# Requests Overview

Requests library is used to make HTTP requests. To use Requests library, link to `Requests` and include `Requests_API_DIR` to have necessery include files. A snippet of the CMakeLists.txt file might look as following:

```
project(CustomService)

# Include directory for Requests library
include_directories(${Requests_API_DIR})

# Local CustomService's *.cpp file(s)
set(CPP_FILES CustomService.cpp)

# Create CustomService shared library
add_library(${PROJECT_NAME} SHARED ${CPP_FILES})

# Link to Requests library
target_link_libraries(${PROJECT_NAME} Requests)
```

All HTTP requests are made within Reqeusts instance, hence to make network operation Requests instance must be created first:

```c++
#include "Requests/Reqeusts.h"

int main() {
    Http::RequestsUPtr requests = Http::Reqeusts::CreateInstance();
    if (requests) {
        // perform the request here
    }
}
```

`Http::Reqeusts::CreateInstance()` will create the instance of the Requests and will return the unique pointer to the instance. When the Requests instance is created, internal thread pool is also created in the background to execute HTTP requests.

As Reqeusts instance is used to execute many HTTP requests, ideally one Reqeusts instance should be created and shared throughout the entire application. (Creating the Reqeusts instances frequently could make technical overhead as the internal thread pool is always created in the background.)

When the Requests instance is being destroyed, internal thread pool will also get destroyed stopping all thread workers to join them. While shuting down of the thread pool is taking place, any thread worker executing the HTTP request cannot be terminated before 1) the ongoing request and the associated resposne handler is finished, or 2) the ongoing request is explicitly terminated using request's handler. Additionally, while shutting down thread pool any tasks pending in the queue for execution will be discharged.

## Creating the HTTP request

The Request instance represents a single HTTP request.

The only way to create the Request instance is using the ReqeustBuilder instance. Once the Request instance is created (built from ReqeustBuilder) it cannot be modified. The following snippet creates the Request instance:

```c++
Http::RequestBuilderUPtr requestBuilder = Http::ReqeustBuilder::CreatInstance();
if (requestBuilder) {
    requestBuilder->SetMethod(Http::Method::GET);
    requestBuilder->SetUrl("http://localhost/contacts/");
    requestBuilder->SetHeader("Accept", "application/json");
    
    Http::RequestUPtr request = requestBuilder->Build(); // Creates the Request instance
    if (request) {
        // request can be now submitted for execution
    }
}

```

The following snippet provides the implementation for creating the GET request:

```c++
#include "Requests/Reqeusts.h"
#include "Requests/ReqeustBuilder.h"
#include "Requests/Resposne.h"
#include "Requests/MethodEnum.h"

#include <string>
#include <iostream>

int main() {
    // 1. creates the Requests instance in order to make the HTTP request
    Http::RequestsUPtr requests = Http::Reqeusts::CreateInstance();
    if (requests) {
        // 2. creates the RequestBuilder instance in order to fill the data for one request
        Http::RequestBuilderUPtr requestBuilder = Http::ReqeustBuilder::CreatInstance();
        if (requestBuilder) {
            requestBuilder->SetMethod(Http::Method::GET);
            requestBuilder->SetUrl("http://localhost/contacts/");
            requestBuilder->SetHeader("Accept", "application/json");
            
            // 3. Submits the request for execution
            requests->Submit(requestBuilder->Build(), [](Http::ResponseUPtr response) {
                std::cout 
                    << std::string(static_cast<char*>(response->GetContent()), response->GetContentLength()) 
                    << std::endl;
            });
        }
    }
    return 0;
}
```
To make any HTTP request, Requests instance must be created, as it is done in the first step. In the second step, RequestBuilder instance is created and filled with custom data in order to make a single HTTP request. In the third step, the Request instance is built from the `requestBuilder` and submitted for execution. 

After the HTTP request has been executed by the thread worker from the underlying thread pool, thread worker will perform the accompanying response handler (passed as lambda function to `Submit`).

## Sharing RequestBuilder as default context for HTTP requests

```c++
#include "Requests/Reqeusts.h"
#include "Requests/ReqeustBuilder.h"
#include "Requests/Resposne.h"
#include "Requests/MethodEnum.h"

#include <string>
#include <iostream>

int main() {
    // 1. creates the Requests instance in order to make the HTTP request
    Http::RequestsUPtr requests = Http::Reqeusts::CreateInstance();
    if (requests) {
        // 2. creates the RequestBuilder instance to store data shared by HTTP requests
        Http::RequestBuilderUPtr defaultContext = Http::ReqeustBuilder::CreatInstance();
        if (defaultContext) {
            // All HTTP requests derived from defaultContext are:
            // - GET requests 
            defaultContext->SetMethod(Http::Method::GET);
            // - accepting only JSON
            defaultContext->SetHeader("Accept", "application/json");
            
            // 3. Creating the request to get all contacts
            Http::RequestBuilderUPtr getContactsRequestBuilder = defaultContext->Copy();
            if (getContactsRequestBuilder) {
                getContactsRequestBuilder->SetUrl("http://localhost/contacts/");
                requests->Submit(getContactsRequestBuilder->Build(), [](Http::ResponseUPtr response) {
                    // handle resposne here
                });
            }
            
            // 4. Creating the request to get a single contact
            Http::RequestBuilderUPtr getSingleContactRequestBuilder = defaultContext->Copy();
            if (getSingleContactRequestBuilder) {
                getSingleContactRequestBuilder->SetUrl("http://localhost/contacts/1/");
                requests->Submit(getSingleContactRequestBuilder->Build(), [](Http::ResponseUPtr response) {
                    // handle resposne here
                });
            }
        }
    }
}
```

## Requests API

```c++
static RequestsUPtr CreateInstance();
```
Creates the Requests instance. While creating the instance, internal thread pool which executes HTTP requests is also created in the background. This thread pool is destroyed when associated Reqeusts instance is being destroyed.
```c++
virtual void Submit(RequestUPtr request, ResponseHandlerType responseHandler);
```
Adds the `request` to the end of the background queue of pending requests. After the `request` has been executed, `responseHandler` is performed in the context of the thread worker which executed the `request`.
```c++
virtual void Urgent(RequestUPtr request, ResponseHandlerType responseHandler);
```
Adds the `request` to the front of the background queue of pending requests, so the `request` can be executed as soon as possible. After the `request` has been executed, `responseHandler` is performed in the context of the thread worker which executed the `request`.

## Request API
```c++
virtual Method GetMethod() = 0;
```
Returns the method associated to the request
```c++   
virtual std::string GetUrl() = 0;
```
Returns the URL associated to the request
```c++
virtual ProtocolVersion GetProtocolVersion() = 0;
```
Returns the HTTP protocol version associated to the request
```c++
virtual std::map<std::string, std::string> GetHeaders() = 0;
```
Returns the list of all headers which are explicitly set with `RequestBuilder::SetHeader` method. Note that underlying implementation may also include additional headers.
```c++
virtual std::string GetHeaderValue(std::string headerKey) = 0;
```
Returns the value of the header `headerKey`. If the specified header does not exist, empty string is returned.
```c++
virtual bool HeaderExists(const std::string& headerKey) = 0;
```
Returns whether the header `headerKey` exists. Only headers explicitly set with `RequestBuilder::SetHeader` method encounters while checking if the given header exists. Note that underlying implementation may also include additional headers.
```c++
virtual void* GetContent() = 0;
```
Returns the entity-body content set to this request with `RequestBuilder::SetContent` method. If content is not set, zero is returned. The returned content is not a copy.
```c++
virtual size_t GetContentLength() = 0;
```
Returns the size (in bytes) of the content. If content is not set, zero is returned.
