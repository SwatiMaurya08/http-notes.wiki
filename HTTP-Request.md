## HTTP Request

An HTTP client sends an HTTP request to a server in the form of a request message which includes following format:

* A Request-line
* Zero or more header (General|Request|Entity) fields followed by CRLF
* An empty line (i.e., a line with nothing preceding the CRLF) 
indicating the end of the header fields
* Optionally a message-body

### Request-Line

The Request-Line begins with a method token, followed by the Request-URI and the protocol version, and ending with CRLF. The elements are separated by space SP characters.

Request-Line = Method SP Request-URI SP HTTP-Version CRLF

### Request Method

The request method indicates the method to be performed on the resource identified by the given Request-URI. The method is case-sensitive and should always be mentioned in uppercase.

1. **GET** - The GET method is used to retrieve information from the given server using a given URI. Requests using GET should only retrieve data and should have no other effect on the data.
2. **HEAD** - Same as GET, but it transfers the status line and the header section only.
3. **POST**- A POST request is used to send data to the server, for example, customer information, file upload, etc. using HTML forms.
4. **PUT** - Replaces all the current representations of the target resource with the uploaded content.
5. **DELETE** - Removes all the current representations of the target resource given by URI.
6. **CONNECT** - Establishes a tunnel to the server identified by a given URI.
7. **OPTIONS** - Describe the communication options for the target resource.
8. **TRACE** - Performs a message loop back test along with the path to the target resource.

### Request-URI

The Request-URI is a Uniform Resource Identifier and identifies the resource upon which to apply the request. Following are the most commonly used forms to specify an URI:

Request-URI = "*" | absoluteURI | abs_path | authority

### Request Header Fields

We will study General-header and Entity-header in a separate chapter when we will learn HTTP header fields. For now, let's check what Request header fields are.

The request-header fields allow the client to pass additional information about the request, and about the client itself, to the server. These fields act as request modifiers.Here is a list of some important Request-header fields that can be used based on the requirement:

1. Accept-Charset
2. Accept-Encoding
3. Accept-Language
4. Authorization
5. Expect
6. From
7. Host
8. If-Match
9. If-Modified-Since
10. If-None-Match
11. If-Range
12. If-Unmodified-Since
13. Max-Forwards
14. Proxy-Authorization
15. Range
16. Referer
17. TE
18. User-Agent
