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

> ![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/3b36d2f5-aae5-4300-806b-e7fc3b27fff5)

> ![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/837ad7e3-4817-4a22-b3ab-71e58acd298d)

> SOLVED

***


# LAB - 6

## DOM XSS in jQuery selector sink using a hashchange event

- About

  - This lab contains a DOM-based cross-site scripting vulnerability on the home page. 
  - It uses jQuery's `$()` selector function to auto-scroll to a given post, whose title is passed via the `location.hash` property.
  - To solve the lab, deliver an exploit to the victim that calls the `print()` function in their browser.

**(a)** Lab Set up

- Select : **Go to Exploit Server**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/e7314d4f-0f47-4fe4-ae25-316b8fc7a00a)

**(b)** Store & View Exploit

- In the **Body** section, add the following **malicious** `iframe` :

  - `<iframe src="https://YOUR-LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/45afab91-87d5-4867-95c0-8b5ae3b75d36)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/236382b0-7eb7-44de-a045-339730fa7424)

> STORE THE EXPLOIT

> Click `View exploit` to confirm that the `print()` function is **called**.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/232a7b87-6602-426b-8c3f-d8dc4796bd14)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/d40d8e8e-caf0-4c74-96d7-4d0d4f779617)

> We can Observe that the Print Function is being called.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/bef3f7d2-6cb5-43c0-a455-20071feb5c13)

> SOLVED

***

# LAB - 7

## Reflected XSS into attribute with angle brackets HTML-encoded

- About

  - This lab contains a reflected cross-site scripting vulnerability in the search blog functionality where angle brackets are HTML-encoded.
  - To solve this lab, perform a cross-site scripting attack that injects an attribute and calls the alert function.

**(a)** Search some Alpha Numeric String and use Burp

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/dd5eca8f-1fa0-4b5d-8866-c91bf2f579bf)

> Send to Repeater

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/ddc8fc5a-3563-4b00-b588-eaac98866f0e)

- Replace the input with the following payload to escape the quoted attribute and inject an event handler:

   - `"onmouseover="alert(1)`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/667ec7eb-053e-45f6-be79-2d3c6541e341)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/8bb3d0bc-7cc7-40f1-937e-a979ba1c916d)

> SOLVED

***

# LAB - 8

## Stored XSS into anchor href attribute with double quotes HTML-encoded

- About

  - This lab contains a stored cross-site scripting vulnerability in the comment functionality. 
  - To solve this lab, submit a comment that calls the alert function when the comment author name is clicked.

**(a)** Lab Set up

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/51c3e99c-239c-488e-891b-5043c937bb38)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/d4c21d9b-66fb-45a2-a120-496df7f37428)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/5a4aa154-b315-4d43-a527-34731a712db7)



***


# LAB - 9

## Reflected XSS into a JavaScript string with angle brackets HTML encoded

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f22ebf59-8b7a-4d6c-a5c2-2dd4916037b2)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/8fc0e7da-a234-4ee0-872e-b99a0aff1c72)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/01df7e6c-1ccd-446e-a680-cb29ac85f71c)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/c6f35e2f-0c55-44c1-83b0-c986eb77e7f8)


***


# LAB - 10

## DOM XSS in document.write sink using source location.search inside a select element

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/58355422-355d-42d9-8787-e642070e909d)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/50a08f3d-0741-4af0-915d-07fd9599a469)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/2661b968-8f57-43cf-a634-b3affe37665e)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/bdf3e210-32d8-4f8d-9312-372d75f966be)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/b30bd121-59d2-432c-a923-087ccea21255)

***

# LAB - 11

## DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/5327a0b3-881d-479f-9284-e752daef7ff8)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/31151db2-e5ee-478d-928b-8f3bf2bf9c27)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/c5c982a4-d5a5-4305-be0d-dab3de9d6379)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/4231ea14-0910-4077-a22a-21784c684abd)


***

# LAB - 12

## Reflected DOM XSS

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/58a27930-1bcb-4c0a-9bcc-ed1a0c78d68b)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/76da6f8e-a259-4d01-9cde-501abcde124f)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/8170d019-c780-431f-91bf-6a5c3589c2f1)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/4be5cd6c-d9a5-4036-9438-8bac02d896a8)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/683c1fb7-3453-42c1-8042-21adea41d508)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/360cefcd-5e23-44b3-a11d-79b6450b376c)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/4897437c-5e37-42d6-9ecd-3aa69b716f25)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/91449e8d-2910-4303-985f-c274b21fe8df)


***

# LAB - 13

## Stored DOM XSS

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/162d102f-b7a0-405b-8043-4baf662b1eb2)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/31f6e216-9a6e-4723-ab1e-f40acc427667)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/67c215f5-86a4-4096-943f-9473c8f03a0b)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/88ef949e-92f9-4aca-87d2-bc0be81456c6)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a398723c-e57b-4cc8-951f-7b69db1dc44a)

***

# LAB - 14

## Reflected XSS into HTML context with most tags and attributes blocked

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/be0f0875-8bf8-445b-bffb-fa86421218f1)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f10bd146-8caa-42fb-93ce-e28c4ba658d2)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/07409317-8b43-4b39-8b08-ec3762b2e6ce)


***

# LAB - 17

## Reflected XSS in canonical link tag

- About

  - This lab reflects user input in a canonical link tag and escapes angle brackets.
  - To solve the lab, perform a cross-site scripting attack on the home page that injects an attribute that calls the alert function.
  - To assist with your exploit, you can assume that the simulated user will press the following key combinations:
      - ALT+SHIFT+X
      - CTRL+ALT+X
      - Alt+X
  - Please note that the intended solution to this lab is only possible in Chrome.

**(a)** Open Burp Chrome Browser

  - Visit the following URL, replacing YOUR-LAB-ID with your lab ID

    - `https://YOUR-LAB-ID.web-security-academy.net/?%27accesskey=%27x%27onclick=%27alert(1)`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/9a4f0411-cd20-4c37-b591-5c1d4c2b0ca5)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/eeeebd6f-3dc7-472b-9994-5390ac1dd3bc)

> SOLVED

***















