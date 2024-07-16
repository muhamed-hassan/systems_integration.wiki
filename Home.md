![geometry](https://user-images.githubusercontent.com/17825804/221249419-2aec79b5-be79-4af0-91f2-09efce73ddbf.jpg)

***

### Prerequisite:
[CRUD operations example using a RESTful Web Service](https://github.com/muhamed-hassan/customer-service-api)

***

Nice to check this [valuable reference](https://www.enterpriseintegrationpatterns.com/patterns/messaging/toc.html) upon need according to the use cases on hand.

***

### Examples using various HTTP-Verbs based on [RMM](https://github.com/muhamed-hassan/rmm)

```
- GET [200 OK -> SUCCESS]
    a. request to fetch 1 element using its id
        i. URI [/resources/{idOfResource}]
    b. request to fetch sized data with query string usage
        i. URI [/resources?pageNumber=pageNumberValue&pageSize=pageSizeValue]
            - `pageNumber`: numbering will start from 1 and will act as a cursor over the requested data
            - `sort` [is part of UI presentation concern and it's better not to be included in this context]
    c. request to mimic server error
        i. URI [/resources/server_error] -> [500 INTERNAL_SERVER_ERROR]
- POST [201 CREATED -> SUCCESS]
    a. request to create a new element over backend side
        i. URI [/resources]
    b. request to mimic server error
        i. URI [/resources/server_error] -> [500 INTERNAL_SERVER_ERROR]
- DELETE [204 NO_CONTENT -> SUCCESS]
    a. request to delete an existing 1 element over backend side using its id
        i. URI [/resources/{idOfResource}]
    b. request to mimic server error
        i. URI [/resources/server_error] -> [500 INTERNAL_SERVER_ERROR]
- PUT [204 NO_CONTENT -> SUCCESS]
    a. request to update an existing 1 element over backend side using its id
        i. URI [/resources/{idOfResource}]
    b. request to mimic server error
        i. URI [/resources/server_error] -> [500 INTERNAL_SERVER_ERROR]
```

***

### Usages:

* Useful in [asynchronous](https://en.wikipedia.org/wiki/Asynchrony_(computer_programming)) processing in action as having scheduled-jobs to do certain things.

* Also it can be used in android-apps that acts as a client-system to the backend-system and this form considered a synchronous one.

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)

***

![Vector-495300389-2-1](https://user-images.githubusercontent.com/17825804/221248963-cc1094ea-c448-46c4-b625-096c13a84417.png)