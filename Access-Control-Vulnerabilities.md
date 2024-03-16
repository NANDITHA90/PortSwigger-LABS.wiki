# LAB - 1

## Unprotected Admin Functionality

- About

  - This lab has an **unprotected admin panel**.
  - Solve the lab by deleting the user `carlos`

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/e9ba6693-7d14-4bc3-a10d-6a71752ba272)

**(b)** Type in URL

- Type :

    -  `/robots.txt`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f31b0772-23b4-43a8-8f35-03a2f4d91ac0)

**(c)** Type For Administrator Panel

- Type 

  - `/administrator-panel`

> Delete the User : `Carlos`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/bc41ce10-2e64-4726-ab49-993fd7a22ee2)

**(d)** Delete User

- After Deleting the user : 

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/0277bbe1-3a60-4c39-9193-7e0fc345454a)

> SOLVED


***


# LAB - 2

## Unprotected Admin Functionality with Unpredictable URL

- About

  - This lab has an **unprotected admin panel**. 
  - It's located at an **unpredictable location**, but the location is **disclosed somewhere** in the application.
  - Solve the lab by accessing the admin panel, and using it to delete the user `carlos`

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/8ef0199f-a3f6-4069-a4a5-93d528fdce13)

- Go to `Page` > `Righ-Click` > Select : `View Page Source` 

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/51b5b426-0337-4a29-add4-9889360c6921)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/6934752f-6859-4e02-88f6-248816d13ff8)

> Copy : `/admin-r4niqc`

- Append to URL : `/admin-r4niqc`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/874636cd-3241-47ae-87e7-beda27e80a2f)

- Delete the User : `Carlos`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/30cde1c7-047d-47a3-abee-aebecbdee7b3)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a9ebf24a-9c91-47fe-9cd0-c7f5d610242b)

> SOLVED


***


# LAB - 3

## User role controlled by request parameter

- About

  - This lab has an admin panel at `/admin`, which identifies administrators using a **forgeable cookie**.
  - Solve the lab by accessing the **admin panel** and using it to **delete** the user `carlos`.
  - You can log in to your own account using the following credentials: `wiener : peter`

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/543b8e99-cf46-49c5-bc56-888b9d46b06f)

- Browse : `/admin`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/31676834-9863-4a52-aba5-b10da03bc4e1)

- Login Page : 

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/0f33d1d1-c811-408e-b964-cdfb5f534184)

- Login with the Credentials and Use Burp Suite

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f1b75842-1240-49b4-8ab7-9cde42bd2541)

> We can observe that the **Admin** Cookie is Set to **FALSE** ----> `Admin=False`

- Change the Value to `TRUE`

  - `Admin=true`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/9795ddec-d6ca-4ffa-8b96-778a1e6b88f5)

> The Cookie is Set to True now.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/536ae9ea-67f9-41a4-b5e9-7d11844b9585)

- Now, Forward the Proxy 
- Go to Admin Panel
- Let it Load

- Delete the **User** : `Carlos`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/c2fa1515-a087-4b18-b7f6-981c4d97e4f0)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/2464ba17-79f1-4e3d-974d-cabb66cb5708)

> SOLVED


***

# LAB - 4

## User role can be modified in user profile

- About

  - This lab has an admin panel at `/admin`. 
  - It's only accessible to **logged-in users** with a `roleid` of `2`.
  - Solve the lab by accessing the **admin panel** and using it to **delete** the **user** `carlos`.
  - You can log in to your own account using the following credentials: `wiener : peter`

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/3540a99d-c7fd-45f4-a4c7-676bb8adda81)

- Open My Account
- Give the Credentials
- After Logging-IN, Type the Updated E-mail
- Update the Email 
- While Updating, Use Burp Suite to capture the E-mail.

**(b)** Burp Suite

> Capture it in **Proxy** 

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/3a92f485-39e7-47c1-8500-376cd4cf7f21)

> Send it to the **REPEATER**

> After Clicking on Send from the **Request**, we can observe the `ROLEID : 1` in the **Response** Side

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/ddfd5853-7433-4de3-9579-f96d80a073be)

- Now Convert it to `2`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/ad35530a-99cd-4667-953f-8e6135c59654)

- Now you can Access the Admin Panel (As it's Logged-IN)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/5c3a32a2-636e-42f9-a1ab-cd634b8b4e46)

- Now, Delete the User : `Carlos`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/e2fc7378-2af2-4e2a-b37e-a5e33b0d5e0d)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/21a32c30-6256-4522-983b-cd11b6240fdd)

> SOLVED


***

# LAB - 5

## User ID controlled by request parameter

- About

  - This lab has a **horizontal privilege escalation vulnerability** on the user account page.
  - To solve the lab, obtain the **API key** for the **user** `carlos` and submit it as the solution.
  - You can log in to your own account using the following credentials: `wiener : peter`

**(a)** Open the Lab Experiment 

  - Page

> Wiener Account Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/97c4885c-49cc-4687-b20e-bef87230e033)

- Go to Burp Suite
- Capture the **ID in Proxy**
- Send to **Repeater**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/262b1d73-3db9-43a4-bf29-7b7d32a415ea)

- When the **Request** is **SENT**, we can observe the **API KEY** in the **Response**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/463e1864-f262-47fc-8fc8-ba4f58a14342)

- Change the Users' ID to `Carlos`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/ae9ee8cb-34bc-4c24-a071-5fb57ab8633b)

> Now, we got the API KEY for Carlos also

- Submit the API KEY

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a9f34b78-49be-4c3e-873d-6cc88ea3b61c)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/49971e18-6eb6-4f70-89ea-bf192a3dab5c)

> SOLVED


***

# LAB - 6

## User ID controlled by request parameter, with unpredictable user IDs

- About

  - This lab has a **horizontal privilege escalation vulnerability** on the user account page, but identifies **users with GUIDs**.
  - To solve the lab, find the **GUID** for `carlos`, then submit his `API key` as the solution.
  - You can log in to your own account using the following credentials: `wiener : peter`

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/0b2c9577-fe82-4811-bf5e-5b7362e59c1c)

- Find a blog post by `carlos`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/41e5ac89-a2d5-4025-a1ca-eec61ad279f8)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a4ecced0-f09b-4345-befa-c1e8b5da3733)

- When you click on CARLOS, you'll get an USERID

> **userId**=`64207431-ec63-44cb-ab1a-32cbe44448de`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/b80cfa2b-a91a-4fbb-a3d6-8104f561b6ec)

- Logging-IN with given Credentials

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/472eeaba-c1a7-42cb-964a-d52aebacd7fc)

- Send this to REPEATER

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a36e8906-87f1-4bb3-b0d0-50864a06613b)

- Convert it to other ID

  - **userId**=`64207431-ec63-44cb-ab1a-32cbe44448de`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/06884c9f-793e-4823-84f1-ee400c8c716c)

> We get the API KEY of Carlos

- Copy it and Submit it

  - `n2itHDef01LH03U02oLWtRpbBpnZiiyl`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/42e8702f-6cbf-4975-b0ab-4f406915ba51)

> SOVED


***

# LAB - 7

## User ID Controlled by Request Parameter with Data Leakage in Redirect

- About

  - This lab contains an **access control vulnerability** where sensitive information is leaked in the body of a redirect response.
  - To solve the lab, obtain the API key for the user `carlos` and submit it as the solution.
  - You can log in to your own account using the following credentials: `wiener : peter`

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/d21a7ef8-586b-49db-be3b-22965f965be4)

**(b)** Burp Suite

- Logging-IN using Credentials

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/708c6b0d-1c8e-42a3-aef5-1bec29bcb42e)

- Send to Repeater

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a3b62735-7cbf-435d-877b-ec08b72b1ebd)

- Changing the ID parameter to `carlos`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/eaa59e34-5cb1-439f-9473-9a377dcc2a82)

- Submit the API KEY

  - `OLOH3b4r1FeUAsCYTxCX2fxXmzWzpVC6`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/366f3c64-ea4e-4b23-bd56-24df4eab0466)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/5f47446d-6bbd-4c97-a95e-8fc58538bfbc)

> SOLVED


***

# LAB - 8

## User ID Controlled by Request Parameter with Password Disclosure

- About

  - This lab has user account page that contains the current user's existing password, prefilled in a masked input.
  - To solve the lab, retrieve the administrator's password, then use it to **delete** the user `carlos`.
  - You can log in to your own account using the following credentials: `wiener : peter`

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/1ea6407a-34d5-4562-8e96-756822a6b289)

**(b)** Burp Suite

- Logging-IN using Credentials

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/d7b77033-4584-422d-b34e-e0bacb5646c8)

- Send to Repeater

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/6621d278-baf3-4371-a80d-2372b7418d76)

- Change ID Parameter to `Administator`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/486aa59f-82f1-4d3f-ab49-2138b61b240f)

> Here, We can observe that Administrators'' Password is mentioned : `zpmyzfwtz5zct0cdtote`

> Now, Log into Administrator User with the Password

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/bea0de35-e90e-40a5-8da2-e81c15c9fab8)

- Now, Go to Admin Panel 

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/b65a31c7-3cb6-4413-b2ef-5d0d42681fe1)

- Delete User : `Carlos`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/08b4d2f1-d246-4ebe-9e54-7d2036de63da)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/51f9ff22-a342-4055-8828-774b3d684578)

> SOLVED


***

# LAB - 9

## Insecure Direct Object References

- About

  - This lab stores user chat logs directly on the server's file system, and retrieves them using static URLs.
  - Solve the lab by finding the password for the user `carlos`, and logging into their account.

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/80b4995f-7d31-49e3-b18b-a36b26ae720d)

> Open `LIVE CHAT`

- In **Live Chat** Page : 
 
  -  Enter your **Message** 

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/118f82b0-5cfd-4972-a32e-b3f8cfed0123)

  - Then, Click on **View Transcript**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/80bd66b1-17f3-4f14-892b-dc285e715ca6)

- While using Burp Suite

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/00d03726-c290-4b9f-a337-096f7aa9d8b6)

- Now change the `5.txt` to `1.txt`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/93145e7f-1879-4172-bdb0-0b1ab209db25)

> Now, you got the **PASSWORD** : `17uwftb9facl3xsuzfo8`

> Log IN with the Password

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/003cbe4d-33eb-49a3-aa4a-3810770385c6)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/bde4b131-2797-43db-b516-682c60f3d467)

> SOLVED


***

# LAB - 10

## URL-based Access Control can be Circumvented

- About

  - This website has an unauthenticated admin panel at `/admin`, but a front-end system has been configured to block external access to that path. 
  - However, the back-end application is built on a framework that supports the **X-Original-URL** header.
  - To solve the lab, access the **admin panel** and **delete** the **user** `carlos`

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/5c669a55-54db-4d7a-bca0-a24fe553e7b4)

- Open **Admin Panel**

-While Accessing `/admin` : **Access Denied**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/bb68cbc4-f7e1-4b04-bc90-c7bd4029bf8a)

- Using Burp Suite

  - Send to Repeater

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/316f567e-dd79-45a9-8ffc-3ea1128cd2f6)

- Change the URL in the request line to `/` and **add** the HTTP header `X-Original-URL: /invalid`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/963cb5cb-4164-418a-b588-758fb3f830df)

- Response : `NOT FOUND`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/3e3a6c7c-2fae-4207-9440-2cfa7303d84c)

- Change the value of the **X-Original-URL** header to `/admin` 

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/dea514cd-6997-49d4-80ad-7a28d4356518)

> Can now Access the Admin Page

- To delete carlos

  - add : `?username=carlos` to the real query string
  - change the **X-Original-URL** path to `/admin/delete`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/1a52d206-fed3-4822-a20f-b7e0d8ef995c)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/23d2ad58-726d-4d14-9119-6003a6afc037)

> SOLVED


***

# LAB - 11

## Method-Based Access Control can be Circumvented

- About

  - This lab implements access controls based partly on the HTTP method of requests. 
  - You can familiarize yourself with the admin panel by logging in using the credentials `administrator : admin`.
  - To solve the lab, log in using the credentials `wiener : peter` and exploit the flawed access controls to promote yourself to become an administrator

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/07b078f6-560e-4d38-a2ed-33d668d9775a)

- Log IN using Administrator Credentials

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/4ac7c25f-2124-450d-a48e-41f4a182b0a2)

- Go to Admin Panel

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f9b2a2f3-dde4-48ac-b49b-e0404e53f2bc)

- Promote `carlos`, and send the **HTTP** request to **Burp Repeater**.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/de1aa89e-3a2f-4cdc-b620-7182d17de886)

- Now, Open an INCOGNITO TAB and Log IN with Normal User Credential : `wiener : peter` 

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a5561bb2-c08b-44da-84f5-d0f8e92f0c63)

- Burp Suite
  
  - Copy the Session Cookie

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/8efefdf6-e62c-4cd7-a074-808ec7ba94cc)

- Replace the Session Cookie from the Administrator Session Cookie to the copied one from Normal User

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/b62ca705-67cc-402f-95fd-42c428a476ca)

> Unauthorized

- Change the method from `POST` to `POSTX` and observe that the response changes to `missing parameter`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/6851a346-b9c3-4ebc-a929-4e59d8f25e99)

- Convert the request to use the `GET` method by **right-clicking** and selecting `Change request method`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f44a96d8-7e08-434e-9ef2-fabc156be650)

- Change the username parameter to your username and resend the request

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/aec0e5bb-b8eb-4192-96e7-2faafa2248fe)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/de66fc2a-ba01-4e88-9609-44c0ac1c7f6e)

> SOLVED


***

# LAB - 12

## Multi-Step Process with No Access Control on One Step

- About

  - This lab has an admin panel with a flawed multi-step process for changing a **user's role**. 
  - You can familiarize yourself with the **admin** panel by logging in using the credentials `administrator : admin`
  - To solve the lab, log in using the credentials `wiener : peter` and exploit the flawed access controls to promote yourself to become an administrator.

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f15247da-2405-4ab9-b50e-89d971e2c38d)

- Go to My Account
- Log IN with Administrator Credentials
- Go to Admin Panel

- Upgrade `Carlos` and send the HTTP Request to Burp Repeater

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/693d8a17-b53c-4740-922f-145f67355542)

- Now Open Incognito Tab 
- Log IN with Normal User Credentials
- Send the HTTP Request to Burp Repeater

- Copy the Session Cookie

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/29c7de51-f292-486e-a86b-fe70b83050ce)

- Copy the Session Cookie of the Normal User and paste it in the Admin User Session Cookie
- Change the Name to `WIENER`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/9803bf2a-544b-4c7d-8c0d-79e1d44bf73e)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/fcd02e8d-b7a9-4e17-9bc4-fe2e8df4f01b)

> SOLVED


***
 
# LAB - 13

## Referrer-Based Access Control

- About

  - This lab controls access to certain admin functionality based on the **Referrer header**. 
  - You can familiarize yourself with the admin panel by logging in using the credentials `administrator : admin`.
  - To solve the lab, log in using the credentials `wiener : peter` and exploit the flawed access controls to promote yourself to become an `administrator`

**(a)** Open the Lab Experiment 

  - Page

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/21cb6d5b-51f9-407e-8114-5ac04fd57978)

- Go to My Account
- Log IN with Administrator Credentials
- Go to Admin Panel
- Upgrade User Carlos and send the HTTP request to Burp Repeater

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/85350ca3-7b3f-4f96-8fb1-4f461169530b)

- Open Incognito Tab and Log IN using Normal User Credentials
- Send the HTTP Request to Burp Repeater

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/b309fafc-2e32-4b95-a280-0d8521b4bbf0)

- Browse : `/admin-roles?username=carlos&action=upgrade` 
- Observe that the request is treated as `unauthorized` due to the absent **Referer** header.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/e0920312-9e48-4c4d-a606-b89a18174c86)

- Copy the Normal User Session Cookie and use it in the Admin Session Cookie and change the name to `wiener`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/eb26ee38-3b6c-4d18-84f6-529e883fb839)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/b6e9329c-1e91-48e7-9b91-4cbb2387b1a9)

> SOLVED


***





























































****