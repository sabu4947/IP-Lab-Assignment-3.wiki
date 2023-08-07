1. Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?
 
As per the screenshot given below, it is found that Http version 1.1 is running in my browser. Both refers to the 1.1 Version


![http version](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/3391c066-e987-4d83-903a-fcc7284c95b8)


2.What languages (if any) do your browser indicate that it can accept to the server?

As per the screenshot given below, The Language my browser indicates is en-US


![http language](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/1693e53f-8d6e-4992-ba45-452fe2f0d25d)


3.What is the IP address of your computer? Of the gaia.cs.umass.edu server?

As per screenshot given below, the answer is mentioned below

![http ip address](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/c438af2d-bf15-4da7-ad42-0fa80a01b532)

4.What is the status code returned from the server to your browser?

As per screenshot given below, status code is HTTP/1.1 200 OK (text/html)

![status code](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/5ef2fa1c-4290-47cc-b5c8-553b4343020c)

5.When was the HTML file that you are retrieving last modified at the server?

As per the screenshot, Last modified Date: Sun, 06 Aug 2023 10:23:52 GMT


![last date modified](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/be93fe0b-c55b-4376-93a6-8eeb88bb72a2)


6.How many bytes of content are being returned to your browser?

As per screenshot: Content length: 128


![content length](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/715992f5-8003-4eac-9a63-e0250ba9fcb8)

7.By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.

No.

![raw data](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/9c1d41e9-f241-4fa8-8b74-149e2cdf6bd3)


8.Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET?

No.

![http get](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/adf50131-1044-4f9a-9aef-933557466231)


9.Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?

Yes, the content is displayed in Line based Text Data


![contents](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/04157f53-a830-4e50-ad6e-c086b60cc0b6)



10.Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIED-SINCE:” header?

Yes, the information is Mon,07 Aug 2023 05:59:01 GMT\r\n


![if modified since](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/3e42d14f-e347-47ca-8713-3f58d63c9418)



11.What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the file’s contents? Explain.

The status code and phrase returned from the server is HTTP/1.1 304 Not Modified.The server did not return the contents of the file because the browser simply retrieved the contents from its cache.


![not modified](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/4074e009-339c-4833-bf7f-60f7d65e53b0)

12.How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill or Rights?

1 HTTP Get request sent by browser


![http get ](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/cacc4671-2dc9-4d31-8e2f-8e845a2bc8b2)


13.Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request?

Packet number is 40 and 304 Not Modified


![stat phrase](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/d186812d-9a9f-473a-89b3-8f0b79a6c565)



14.What is the status code and phrase in the response?

Status Code : 304 & Not Modified


![status code2](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/53364b65-8282-4a8f-81be-a43d6c3fef9f)


15.How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?

TCP segments needed to carry single HTTP response-4


![reassambled](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/ac2ad3da-0754-4fc3-b4a2-4434b7f7cc64)




16.What is the server’s response (status code and phrase) in response to the initial HTTP GET message from your browser?

Solution: Status code ->401 and Phrase -> Unauthorized.


![unauthorized](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/5ea8019d-4e8d-4fd3-8d8d-9a2b0e62f464)

17.When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?


![authorization](https://github.com/sabu4947/IP-Lab-Assignment-3/assets/54542719/60bfc188-9ca1-43e6-bb4e-9ae4512a8fb5)










