
# Http Gateway Layer

## Description

In order to get information about any http URL such as header information, response status and response body etc., by making an external API call, we need to set up a Gateway Layer in our application through which GET and POST requests can be performed.

* **The http protocol** : The http protocol is the client server-based architecture where web browsers, robots and search engines, etc., acts like http clients, and the server acts as a server.
The http client requests a URL, which is having a protocol version, a domain name followed by the file or directories name. The http server responds, including the message’s protocol version and a success or error code, followed by a MIME-like message containing server information, entity meta-information, and possible entity-body content.


* **HttpURLconnection** : It is a http specific URLConnection. It works for http protocol only.
    * This abstract class extends URLconnection class which is present in ***java.net*** package
    * It extends from URLconnection with some extra http related functionalities.

To test our code with some useful endpoints, we needed a test server. Below are some snapshots of our code validation using the test servers as follows:
* http://httpbin.org/get : for GET request
* http://httpbin.org/post : for POST request


> ### Instantiating HttpURLConnection class:

![eclipse_hwjVqUtynL](https://user-images.githubusercontent.com/54974620/141426339-3e26f623-9c64-47b5-9f2c-64cfa3ab0ca4.png)

>> Here, ***url*** is the URL object created to establish the connection further.

> ### Reading http header information:

![eclipse_U4FQwK0QPy](https://user-images.githubusercontent.com/54974620/141427106-e2abdf81-a65e-4a0e-92d5-eab2366d90dd.png)
>> We will receive the header information as below after executing above code-
![eclipse_C9Agj0RDzS](https://user-images.githubusercontent.com/54974620/141427767-4129353c-0156-49f2-8885-e75ec8bb894c.png)

> ### Reading the response code of the request:

![eclipse_D3uegnvXzg](https://user-images.githubusercontent.com/54974620/141427256-0007af81-55f8-4736-8328-85838e9eca27.png)
>> We'll receive the response code as **200** - stands for **'OK'**, if the connection is successful, otherwise, we'll receive **status code > 229**.

> ### Reading the response body of the http request:

![eclipse_Z84QmbQ2cq](https://user-images.githubusercontent.com/54974620/141427360-51e17b46-48f0-4eb5-b78a-7b7405cd8a85.png)
>> * We have used *StringBuilder* as a mutable sequence of characters
>> * *InputStreamReader* is there for changing byte streams to character streams
>> * *readLine()* method from BufferedReader class helps reading the texts line by line.
>> Refer below output from the above code-
![eclipse_tU5U5GriT3](https://user-images.githubusercontent.com/54974620/141428407-e09d07e6-7a16-405d-9a5c-ced4d04cb528.png)
>> * As we can see in the above output that *parameters- hero & power* are displayed in the ***form*** key rather than ***args*** key. That is due to the request here being the *POST request*.




**HTTP Gateway Video**

[![GateWay](https://user-images.githubusercontent.com/52003038/135224031-7765c742-b5de-4f12-a3b8-b3919acbe06a.PNG)](https://user-images.githubusercontent.com/65208936/144046230-892b69f2-e99e-4140-9bf0-aa84ed6d4d7e.mp4)



