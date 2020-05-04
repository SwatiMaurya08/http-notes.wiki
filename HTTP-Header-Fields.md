## HTTP Header Fields

HTTP header fields provide required information about the request or response, or about the object sent in the message body. There are four types of HTTP message headers:

**General-header:** These header fields have general applicability for both request and response messages.

**Client Request-header:** These header fields have applicability only for request messages.

**Server Response-header:** These header fields have applicability only for response messages.

**Entity-header:** These header fields define meta information about the entity-body or, if no body is present, about the resource identified by the request.


## General Headers

### Cache-Control

The Cache-Control general-header field is used to specify directives that MUST be obeyed by all the caching system. The syntax is as follows:

Cache-Control : cache-request-directive|cache-response-directive

An HTTP client or server can use the Cache-control general header to specify parameters for the cache or to request certain kinds of documents from the cache. The caching directives are specified in a comma-separated list. For example:

Cache-control: no-cache

