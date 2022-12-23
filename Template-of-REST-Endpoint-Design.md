- Controller: `ControllerName`
- [HttpMethod](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)  Endpoint-URI
- [Request:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_syntax)
  - [Query String](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestParam.html) if any: `Key_1=value_1& ..& Key_N=value_N`
  - Body: BodyName `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` OR NONE
  - [Request Headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields) if any: as a list
- [Response:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Response_syntax)
  - Body: BodyName `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` OR NONE
  - HttpStatus: [HttpStatusNumber](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 
- Data storage READ/ WRITE[[TX](https://en.wikipedia.org/wiki/Database_transaction)]
  - Details about required operations over the data storage
  - READ => No need to use DB transactions 
  - WRITE => You have to use DB transactions, check [@Transactional](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Transactional.html) 

***

**`Hint:`** Nice to check [this](https://en.wikipedia.org/wiki/Data_type) regarding data types.
