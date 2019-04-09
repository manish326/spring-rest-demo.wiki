## Customer API

* POST    /api/customers                               ---Create a new customer
* GET     /api/customers                               ---Read a list of customers
* GET     /api/customers/{customerId}                  ---Read a single customer
* PUT     /api/customers                               ---Update an existing customer
* DELETE  /api/customers/{customerId}                  ---Delete an existing customer

For POST and PUT we will send customer data as JSON in request message body.

## Anti Pattern

**Bad Practices---**

* /api/custometList
* /api/addCustomer
* /api/deleteCustomer
* /api/updateCustomer


Don't include action in the endpoint.

