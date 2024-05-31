## How does the Internet Work?

"Internet is just a long wire that connects two computers to each other". This allows them to communicate by transfering data through this wire.

The computer which sends some sort of data (like for example the files required to load an website) is called a server, and this is computer usually is powered up 24/7. On the other hand, the computer used to access this data is called client.

Below we have a quick overview on how this communication happnes:

1. A user (client) types in a website address (make a request) on their browser, for example
1. This request is then sent to an ISP (Internet Service Provider) which will then repass this request to a DNS (Domain Name Service) server
1. The DNS will look up for the IP (internet protocol) address registered to the webiste address provided
1. The IP address will be sent yo the client computer through the ISP, so then the client can access directly the server computer for that site

```mermaid
sequenceDiagram
Client->>+ISP:Requests a site
ISP->>+DNS:Reaches DNS server
DNS->>+ISP:Returns the IP from the site server
ISP->>+Client:Pass the IP
Client->>+Website Server:Reach the server directly
Website Server->>+Client: Sends HTML, CSS and Javascript
```

<hr>

## How Websites work?

As discussed previously, all that process of communication allows us to retrieve data from specific computers known as servers.

When it comes to **websites** this servers will provide to the client on each request 3 different types of **code** files:

1. HTML - responsible for the content of the website
1. CSS - responsible for the style of the website
1. JavaScript - responsible for the functionality of the website

The browser is a software responsible to decode those three types of files into the actual website.

```mermaid
graph LR
HMTL-- with  ---CSS -- with ---Javascript-- produces ---Website
```
