![the_last_knight_of_the_ruined_throne_by_socialgatheringstar_di8xi91-414w-2x](https://github.com/user-attachments/assets/bf8f1b7d-0836-4522-8677-db0de51b4243)

- **Controller / Client:** `ControllerName / ClientName` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html)
- **[HttpMethod](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)** Endpoint-URI [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestMapping.html)
- **[Request:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_syntax)**
  - [Query string](https://en.wikipedia.org/wiki/Query_string) if any: `key_1=value_1& ..& key_N=value_N` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestParam.html)
    - key_1 => data type
    - ..
    - key_N => data type
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestBody.html)
    - Validation requirements per field if any: as a list
  - [Headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields): as a list
  - [Media type](https://en.wikipedia.org/wiki/Media_type)
- **[Response:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Response_syntax)**
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html)
  - [HttpStatus:](https://en.wikipedia.org/wiki/HTTP#Status_code) [`Hint`](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 
- **Data storage READ/ WRITE[[TX](https://en.wikipedia.org/wiki/Database_transaction)]** [`Hint`](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
  - Details about required operations over the [data storage](https://github.com/muhamed-hassan/safe_planet/wiki/Data-storage-Guideline)
    - READ => No need to use DB transactions 
    - WRITE => You have to use a DB transaction. [`Hint`](https://github.com/muhamed-hassan/system_integration_poc/wiki/DB-WRITE%5BTX%5D)
- **Semi data storage WRITE using [message brokers](https://en.wikipedia.org/wiki/Message_broker) => Used for asynchronous processing purposes AKA unblocking behavior to avoid holding end-user that uses frontend-channels 📱 💻 for a long time**
  - WRITE => You have to produce a message to a [message broker](https://en.wikipedia.org/wiki/Message_broker) to be processed later (Request/Reply Pattern).

***

Nice to check [this](https://en.wikipedia.org/wiki/Data_type) regarding data types.
