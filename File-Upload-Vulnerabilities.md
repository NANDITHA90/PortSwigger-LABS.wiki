

# LAB - 1

## Remote code execution via web shell upload

- About

  - This lab contains a vulnerable image upload function.
  - It doesn't perform any validation on the files users upload before storing them on the server's filesystem.
  - To solve the lab, upload a basic PHP web shell and use it to exfiltrate the contents of the file `/home/carlos/secret`.
  - Submit this secret using the button provided in the lab banner.
  - You can log in to your own account using the following credentials: `wiener : peter`

**(a)** Login 

  - `wiener : peter`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/d25bd706-6250-44da-a0de-726a29498d40)

- After Logging-IN

  - **Intercept** it

  - **Upload** the Picture

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/fb94111d-43dc-4f1d-b423-735324827c74)

- After **Uploading**, you'll get a page.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/80277d35-6775-4bf8-9b93-10338f2772c8)

- Now, Click **Back to My Account**

  - You can observe that the Pic is **Updated**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/443d0474-72ab-48a2-8bfe-85e812648f10)

- In Burp, go to `Proxy > HTTP history`. Click the filter bar to open the Filter settings dialog. Under Filter by MIME type, enable the Images checkbox, then apply your changes.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/d2d073a2-6da9-42ba-86f6-9444fa0d5566)

- **GET**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/b785e9ef-e7d4-42da-9bb9-531a26ed3c08)

> **Send to Repeater**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/207b93a9-f598-4f4d-96b6-28955035a019)

**(b)** Upload File

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/b68b8321-1383-4294-92f5-a043aed9a947)

- Modify the Filename : `myexploit.php`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/06a2424e-47bd-455a-a9c7-4b9267660e68)

- Now Copy the Image data, select it and delete it

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/bc35dc6f-0b18-4ce8-9871-44613c4f936e)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/1f8cc3f2-1c8e-46d9-ba7e-81002cd631be)

- Write a PHP Script

  - `<?php echo file_get_contents('/home/carlos/secret'); ?>`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/ec042f35-5fa1-429f-a92d-bdc87516cf79)

**(c)** Show File

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/db4fb11a-0037-493f-bc28-418830c5aaf1)

- Modify : `myexploit.php`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/37d9ebac-0cc2-42a7-a5ab-52d880d59107)

**(d)** Copy the Response

  - `Sqei0skZLQ6A06VeWa62gLhdYLbzGs53`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/4239d419-3299-414e-9cec-72109f408e44)

- Now, Go to the Lab and Click : Submit Response

- Type the Copied Response

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f05119ae-7e06-41c9-849b-8c0eaf1664aa)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/977bf7c7-472d-4981-9672-83e64e38d720)

> SOLVED


***

# LAB - 2

## Web shell upload via Content-Type restriction bypass

- About

  - This lab contains a vulnerable image upload function.
  - It attempts to prevent users from uploading unexpected file types, but relies on checking user-controllable input to verify this.
  - To solve the lab, upload a basic PHP web shell and use it to exfiltrate the contents of the file `/home/carlos/secret`. 
  - Submit this secret using the button provided in the lab banner.
  - You can log in to your own account using the following credentials: `wiener : peter`

**(a)** Login 

  - `wiener : peter`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/d25bd706-6250-44da-a0de-726a29498d40)

- After Logging-IN

  - **Intercept** it

  - **Upload** the Picture

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/fb94111d-43dc-4f1d-b423-735324827c74)

- After **Uploading**, you'll get a page.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/80277d35-6775-4bf8-9b93-10338f2772c8)

- Now, Click **Back to My Account**

  - You can observe that the Pic is **Updated**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/443d0474-72ab-48a2-8bfe-85e812648f10)

**(b)** GET

- In Burp, go to `Proxy > HTTP history` and notice that your image was fetched using a GET request to `/files/avatars/<YOUR-IMAGE>`. Send this request to Burp Repeater.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/0291be7a-3453-4fb7-bbf1-3fc73fd8ad92)

- Creating : `myexploit.php`

  - `<?php echo file_get_contents('/home/carlos/secret'); ?>`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a811187d-f390-4337-a666-7bdf011de434)

- Attempt to upload this script as your avatar. 
- The response indicates that you are only allowed to upload files with the MIME type `image/jpeg` or `image/png`.

**(c)** POST

- In Burp, go back to the proxy history and find the `POST /my-account/avatar` request that was used to submit the file upload. 
- Send this to Burp Repeater.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/e20fd9a1-d05c-4261-b5e4-24f9167a74ae)

- Send the request. Observe that the response indicates that your file was successfully uploaded.

- Switch to the other Repeater tab containing the `GET /files/avatars/<YOUR-IMAGE>` request. 
- In the path, replace the name of your image file with `myexploit.php` and send the request. 
- Observe that Carlos's secret was returned in the response.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/1e31401b-2023-43f0-a28a-f27063a58aff)

> **Carlos's Secret** : `ndxDHKUrUYLqj4dAnAcWIkjxbuyIbzwu`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/e438fc6c-c9bf-4c9a-8e2d-d211e3576f79)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/5531a8bc-527c-4856-a19b-dc0aa03bd047)
 
> SOLVED


***

# LAB - 3

## Web shell upload via path traversal

- About

  - This lab contains a vulnerable image upload function. 
  - The server is configured to prevent execution of user-supplied files, but this restriction can be bypassed by exploiting a secondary vulnerability.
  - To solve the lab, upload a basic PHP web shell and use it to exfiltrate the contents of the file `/home/carlos/secret`.
  - Submit this secret using the button provided in the lab banner.
  - You can log in to your own account using the following credentials: `wiener : peter`

**(a)** Login 

  - `wiener : peter`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/d25bd706-6250-44da-a0de-726a29498d40)

- After Logging-IN

  - **Intercept** it

  - **Upload** the Picture

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/fb94111d-43dc-4f1d-b423-735324827c74)

- After **Uploading**, you'll get a page.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/80277d35-6775-4bf8-9b93-10338f2772c8)

- Now, Click **Back to My Account**

  - You can observe that the Pic is **Updated**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/443d0474-72ab-48a2-8bfe-85e812648f10)

**(b)** GET

- In Burp, go to `Proxy > HTTP history` and notice that your image was fetched using a GET request to `/files/avatars/<YOUR-IMAGE>`.
- Send this request to Burp Repeater.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/88e9771e-b0bb-4f61-bb78-f749539ce86a)

**(c)** POST

- On `POST`, create a file called `myexploit.php`, containing a script for fetching the contents of Carlos's secret.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/44ea892f-b01e-43dd-830e-5e6da796e419)

> Upload this script as your avatar. Notice that the website doesn't seem to prevent you from uploading PHP files.

- In Burp Repeater, go to the tab containing the `GET /files/avatars/<YOUR-IMAGE>` request. 
- In the path, replace the name of your image file with `myexploit.php` and send the request. 

> Observe that instead of executing the script and returning the output, the server has just returned the contents of the PHP file as plain text.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/e67f841e-9d00-409c-b447-a891b01164cf)

- In Burp's proxy history, find the `POST /my-account/avatar` request that was used to submit the file upload and send it to Burp Repeater.

**(d)** POST Disposition

- In Burp Repeater, go to the tab containing the `POST /my-account/avatar` request
- Find the part of the request body that relates to your PHP file. 
- In the `Content-Disposition header`, change the filename to include a directory traversal sequence

  - `Content-Disposition: form-data; name="avatar"; filename="../myexploit.php"`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/64dccd61-df9c-40b7-a8cc-faf193e0633b)

> Send the request. 

> Notice that the response says the file `avatars/myexploit.php` has been uploaded. 

> This suggests that the server is stripping the directory traversal sequence from the file name.

**(e)** Obfuscate 

- Obfuscate the directory traversal sequence by URL encoding the forward slash (/) character, resulting in : `filename="..%2fexploit.php"`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/0154d5bb-1054-4959-b7cb-83f324724dfe)

> This indicates that the **file name** is being **URL decoded by the server**.

- Now, go back to the Browser
  - Add : `/files/myexploit.php?cmd=ls`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f8035a4d-9cbb-4c7a-a5b7-db73ee3588fd)

- Again
  - Add : `/files/myexploit.php?cmd=whoami`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a4929bd6-ec87-43a7-a664-4df87b011484)

- Go back to the Burp Suite Proxy History

  - Select the Request Containing `whoami`
  - Send to Repeater

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/f16eff66-c1e2-4eed-94ec-d7027cf6f12f)
 
- Click : SEND

> **Carlos's Secret** : `rggsq4lH6CgJUBWBDVCPcUwlhuBQOTeb`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/35dfa4b9-0e43-429f-9da2-8f5f89130dc7)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/979e6e3f-6bcb-450e-84ef-1f2c032e7360)

> SOLVED




























