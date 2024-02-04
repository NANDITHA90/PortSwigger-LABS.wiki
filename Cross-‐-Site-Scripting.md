# LAB - 1  

## Reflected XSS into HTML context with nothing encoded

- About

  - This lab contains a simple reflected cross-site scripting vulnerability in the search functionality.
  - To solve the lab, perform a cross-site scripting attack that calls the alert function.

**(a)** Lab Setup Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/03cd8898-890d-40ad-b94f-0ace7e45bb39)

**(b)** Search

- `<script>alert(1)</script>`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/8b68307c-8db6-427e-80cb-a5591e5646d2)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/ac3c2e5f-c79b-4a4e-9135-bef6e8f52fee)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/ebababa1-5d2b-47dc-9f4e-cb7faa689122)



***


# LAB - 2

## Reflected XSS into HTML context with nothing encoded

- About

  - This lab contains a stored cross-site scripting vulnerability in the comment functionality.
  - To solve this lab, submit a comment that calls the alert function when the blog post is viewed.

**(a)** Lab Setup Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/c7ed4aca-e8f3-416d-805c-4162f9eff10b)

> Select : **View Post**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/2329853d-03b5-43f7-81ad-acc9f739cf31)

> Add a **Comment**

- `<script>alert(1)</script>`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/3c165b9c-82be-4ccc-b5af-9af60f80f3e3)

> Add **NAME**, **EMAIL**, **WEBSITE**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/9d81f435-7c5b-4334-a17b-67469f1dfce0)

> Post Comment

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/d04550f6-09e1-457a-b992-c3395c59a733)

> Go back to the Blog

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/ec5193e0-31f8-4c7e-bfe8-d8815a8e241c)

> Comments

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/4f313b2f-fea6-46c4-a95d-b47246095d7a)

***


# LAB - 3

## DOM XSS in `document.write` sink using source `location.search`

- About

  - This lab contains a DOM-based cross-site scripting vulnerability in the search query tracking functionality. 
  - It uses the JavaScript `document.write` function, which writes data out to the page. 
  - The `document.write` function is called with data from `location.search`, which you can control using the website URL.
  - To solve this lab, perform a cross-site scripting attack that calls the alert function.

**(a)** Entering a Random Alpha-Numeric String in the Search

 - String : `vnanditha1234`

 - In the INSPECT : `<img src="/resources/images/tracker.gif?searchTerms=vnanditha1234">`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/69b8d292-22cf-44b1-9283-95d8031c9c06)

**(b)** Now Open Burp Suite
  
  - Open Browser
  - Paste the link
  - Turn ON Intercept
  - Send to Repeater

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/c9f7bea4-bf58-4cf9-998b-8fe53bb12e97)

**(c)** Add the following to the Code

  - `"><svg onload=alert(1)>`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/e928e04d-1954-444a-a3c2-84a9eef71a01)

**(d)** In Website

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/28508ad1-5fca-47ac-b506-9c13c56c6a6c)


***


# LAB - 4

## DOM XSS in innerHTML sink using source location.search

- About

  - This lab contains a DOM-based cross-site scripting vulnerability in the search blog functionality. 
  - It uses an innerHTML assignment, which changes the HTML contents of a div element, using data from `location.search`.
  - To solve this lab, perform a cross-site scripting attack that calls the alert function.

**(a)** Search

- `<img src=1 onerror=alert(1)>`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/13d2fe01-4656-4d29-9f5c-192be32071c2)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f20282a2-1aa2-4781-93c1-24dd0c12f342)

> SOLVED

***


# LAB - 5

## DOM XSS in jQuery anchor href attribute sink using location.search source

- About

  - This lab contains a DOM-based cross-site scripting vulnerability in the submit feedback page. 
  - It uses the jQuery library's `$` selector function to find an anchor element, and changes its `href` attribute using data from `location.search`.
  - To solve this lab, make the `back` link alert `document.cookie`.

**(a)** Submit Feedback Page

- On the Submit feedback page, change the query parameter returnPath to / followed by a random alphanumeric string.

> Check the Inspect : **vnanditha1234** will be placed inside the `href` attribute.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f3aa45c2-817c-43df-8f6d-6c6e65a37f74)

**(b)** Change returnPath

- `javascript:alert(document.cookie)`

> Hit back

> We get the `Alert Message`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/21c82125-8abc-425f-ae9c-d972c1584e2d)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/669cd6cd-fb2f-4dfc-a8ed-f33617f1b17c)

> SOLVED
