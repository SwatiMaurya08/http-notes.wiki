## HTTP Responses

After receiving and interpreting a request message, a server responds with an HTTP response message:

* A Status-line
* Zero or more header (General|Response|Entity) fields followed by CRLF
* An empty line (i.e., a line with nothing preceding the CRLF) 
indicating the end of the header fields
* Optionally a message-body

### Message Status-Line

A Status-Line consists of the protocol version followed by a numeric status code and its associated textual phrase. The elements are separated by space SP characters.

Status-Line = HTTP-Version SP Status-Code SP Reason-Phrase CRLF

### HTTP Version

A server supporting HTTP version 1.1 will return the following version information:

HTTP-Version = HTTP/1.1

### Status Code

The Status-Code element is a 3-digit integer where first digit of the Status-Code defines the class of response and the last two digits do not have any categorization role. There are 5 values for the first digit:


1. **1xx: Informational** - It means the request was received and the process is continuing.
2. **2xx: Success** -  It means the action was successfully received, understood, and accepted.
3. **3xx: Redirection** - It means further action must be taken in order to complete the request.
4. **4xx: Client Error** - It means the request contains incorrect syntax or cannot be fulfilled.
5. **5xx: Server Error** - It means the server failed to fulfill an apparently valid request.

### Response Header Fields

We will study General-header and Entity-header in a separate chapter when we will learn HTTP header fields. For now, let's check what Response header fields are.

The response-header fields allow the server to pass additional information about the response which cannot be placed in the Status- Line. These header fields give information about the server and about further access to the resource identified by the Request-URI.

1. Accept-Ranges
2. Age
3. ETag
4. Location
5. Proxy-Authenticate
6. Retry-After
7. Server
8. Vary
9. WWW-Authenticate