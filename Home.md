Catnap is a framework for supporting partial JSON and JSONP responses in RESTful web services by allowing users to supply arbitrary queries in the URL.

Catnap supports partial responses in the following web frameworks:

* Spring Boot
* SpringMVC
* RESTEasy
* Jersey

##Table of Contents

* [What is a Partial Response?](https://github.com/gregwhitaker/catnap/wiki/What-is-a-Partial-Response%3F)
* How does Catnap work?

![catnap flow](https://github.com/gregwhitaker/catnap/blob/master/docs/images/catnap_flow.png)

**Response Rendering Steps:**

1. The web framework (Spring, Resteasy, or Jersey) receives a response to render.

2. The web framework calls a Catnap view renderer that supports the requester's desired content type.  The manner in which this call is made depends on the web framework.

3. The Catnap View Renderer calls query parsers to parse the Catnap query expression in the URL.

4. The Catnap query processor maps the parsed query expression to properties on the response object.

5. The Catnap Model Builder walks the response object model and selects fields that match the query expression; building a map of the object as it goes.

6. The Catnap View renders the object map built by the Model Builder to the wire.