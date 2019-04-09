## REST over HTTP

* Post - Create a new entity
* GET - Read a list of entities or single entity
* PUT - Update an existing entity
* DELETE - delete an exiting entity

## Development Process: Hello Rest service (No XML)

**Add maven dependancy for Spring MVC and Jackson project**

`<!-- Add Spring MVC and REST support -->`

`<dependency>`

	`<groupId>org.springframework</groupId>`

	`<artifactId>spring-webmvc</artifactId>`

	`<version>5.0.5.RELEASE</version>`

`</dependency>`
		
`<!-- Add Jackson for JSON converters -->`

`<dependency>`

	`<groupId>com.fasterxml.jackson.core</groupId>`

	`<artifactId>jackson-databind</artifactId>`

	`<version>2.9.5</version>`

`</dependency>`

`<!-- Add Servlet support for Spring's AbstractAnnotationConfigDispatcherServletInitializer -->`

`<dependency>`

	`<groupId>javax.servlet</groupId>`

	`<artifactId>javax.servlet-api</artifactId>`

	`<version>3.1.0</version>`

`</dependency>`

`<!-- Add support for JSP ... get rid of Eclipse error -->	
			 `
`<dependency>`

	`<groupId>javax.servlet.jsp</groupId>`

	`<artifactId>javax.servlet.jsp-api</artifactId>`

	`<version>2.3.1</version>`

`</dependency>`
