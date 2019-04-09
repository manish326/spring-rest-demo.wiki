## Development process

**Create a custom error response data.** 

	class: StudentErrorResponse

**Create a custom exception class**

	class: StudentNotFoundException

**Update REST service to throw exception if student not found**

**Add an exception handler method using @ExceptionHandler.**

* Exception Handler will return a ResponseEntity
* ResponseEntity is a wrapper for the HTTP response object.
* ResponseEntity provies fine-grained control to specify.
* HTTP status code, HTTP headers and Response body

## Spring @ControllerAdvice

* @ControllerAdvice is similiar to an interceptor/filter.
* Pre-process request to controller.
* Post-process response to handle exception.
* perfect for Global-Exception handling. (Not specific to single controller)

**Testing URL:**
* http://localhost:8080/spring-rest-demo/api/students/2
* http://localhost:8080/spring-rest-demo/api/students/222
* http://localhost:8080/spring-rest-demo/api/students/manish