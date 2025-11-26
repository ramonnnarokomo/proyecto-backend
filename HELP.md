# Getting Started

### Reference Documentation
For further reference, please consider the following sections:

* [Official Apache Maven documentation](https://maven.apache.org/guides/index.html)
* [Spring Boot Maven Plugin Reference Guide](https://docs.spring.io/spring-boot/4.0.0-RC2/maven-plugin)
* [Create an OCI image](https://docs.spring.io/spring-boot/4.0.0-RC2/maven-plugin/build-image.html)
* [Spring Data JDBC](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/data/sql.html#data.sql.jdbc)
* [Spring Data JPA](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/data/sql.html#data.sql.jpa-and-spring-data)
* [Spring Data R2DBC](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/data/sql.html#data.sql.r2dbc)
* [Rest Repositories](https://docs.spring.io/spring-boot/4.0.0-RC2/how-to/data-access.html#howto.data-access.exposing-spring-data-repositories-as-rest)
* [Spring Boot DevTools](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/using/devtools.html)
* [Spring for GraphQL](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/web/spring-graphql.html)
* [JDBC API](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/data/sql.html)
* [Jersey](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/web/servlet.html#web.servlet.jersey)
* [Spring Session for JDBC](https://docs.spring.io/spring-session/reference/)
* [HTTP Client](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/io/rest-client.html#io.rest-client.restclient)
* [WebAuthn for Spring Security](https://docs.spring.io/spring-security/reference/servlet/authentication/passkeys.html)
* [Reactive HTTP Client](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/io/rest-client.html#io.rest-client.webclient)
* [Validation](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/io/validation.html)
* [Spring Web](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/web/servlet.html)
* [Spring Webservices](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/io/webservices.html)
* [Spring Reactive Web](https://docs.spring.io/spring-boot/4.0.0-RC2/reference/web/reactive.html)

### Guides
The following guides illustrate how to use some features concretely:

* [Using Spring Data JDBC](https://github.com/spring-projects/spring-data-examples/tree/master/jdbc/basics)
* [Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa/)
* [Accessing data with R2DBC](https://spring.io/guides/gs/accessing-data-r2dbc/)
* [Accessing JPA Data with REST](https://spring.io/guides/gs/accessing-data-rest/)
* [Accessing Neo4j Data with REST](https://spring.io/guides/gs/accessing-neo4j-data-rest/)
* [Accessing MongoDB Data with REST](https://spring.io/guides/gs/accessing-mongodb-data-rest/)
* [Building a GraphQL service](https://spring.io/guides/gs/graphql-server/)
* [Accessing Relational Data using JDBC with Spring](https://spring.io/guides/gs/relational-data-access/)
* [Managing Transactions](https://spring.io/guides/gs/managing-transactions/)
* [Accessing data with MySQL](https://spring.io/guides/gs/accessing-data-mysql/)
* [Validation](https://spring.io/guides/gs/validating-form-input/)
* [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
* [Serving Web Content with Spring MVC](https://spring.io/guides/gs/serving-web-content/)
* [Building REST services with Spring](https://spring.io/guides/tutorials/rest/)
* [Producing a SOAP web service](https://spring.io/guides/gs/producing-web-service/)
* [Building a Reactive RESTful Web Service](https://spring.io/guides/gs/reactive-rest-service/)

### Additional Links
These additional references should also help you:

* [R2DBC Homepage](https://r2dbc.io)

### Maven Parent overrides

Due to Maven's design, elements are inherited from the parent POM to the project POM.
While most of the inheritance is fine, it also inherits unwanted elements like `<license>` and `<developers>` from the parent.
To prevent this, the project POM contains empty overrides for these elements.
If you manually switch to a different parent and actually want the inheritance, you need to remove those overrides.

