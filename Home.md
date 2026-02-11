![34gell-rthegy](https://github.com/user-attachments/assets/cb83779a-d2c6-4f81-914a-654de621f6ad)

# Prerequisite:

Add this [3rd party library](https://github.com/muhamed-hassan/java-http-client) into your **pom.xml** of the **client-system**
  - ```
    <dependency>
        <groupId>com.lib.integration</groupId>
        <artifactId>java-http-client</artifactId>
        <version>1.0</version>
    </dependency>
    ```

***

# Examples using various HTTP-Verbs based on [RMM](https://github.com/muhamed-hassan/rmm)

```
- POST [201 CREATED -> SUCCESS]
    a. request to create a new element over backend side
        i. URI [/resources]
- GET [200 OK -> SUCCESS]
    a. request to fetch 1 element using its id
        i. URI [/resources/{idOfResource}]
    b. request to fetch sized data with query string usage
        i. URI [/resources?pageIndex=pageIndexValue]
            - `pageNumber`: numbering will start from 0 and will act as a cursor over the requested data
            - **Page size** is added as a configuration value in both backend and frontend sides
- PUT [204 NO_CONTENT -> SUCCESS]
    a. request to update an existing 1 element over backend side using its id
        i. URI [/resources/{idOfResource}]
- DELETE [204 NO_CONTENT -> SUCCESS]
    a. request to delete an existing 1 element over backend side using its id
        i. URI [/resources/{idOfResource}]
```

***

# Use cases:

* [Asynchronous](https://en.wikipedia.org/wiki/Asynchrony_(computer_programming)) processing as using the [`client-system`](https://github.com/muhamed-hassan/systems_integration/tree/master/client_system) in:
  - scheduled-jobs **`OR`**
  - messaging

* Synchronous processing as using the [`client-system`](https://github.com/muhamed-hassan/systems_integration/tree/master/client_system) in android-apps.

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)