This [annotation](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Transactional.html) shall be added with each transaction `(function/method call)` in business logic layer.

It's recommended to use optimistic locking mechanisms during **data-write(update)** process:
* [Locking in JPA](https://en.wikibooks.org/wiki/Java_Persistence/Print_version#Locking)
  - [Optimistic Concurrency Control Theory](https://en.wikipedia.org/wiki/Optimistic_concurrency_control)
