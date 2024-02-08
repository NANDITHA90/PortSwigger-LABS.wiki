# LAB - 1  

## File Path Traversal

- About

  - This lab contains a path traversal vulnerability in the display of product images.
  - To solve the lab, retrieve the contents of the `/etc/passwd` file.

**(a)** Intercept 

- Use Burp Suite to intercept and modify a request that fetches a product image.

**(b)** Modify

- Modify : `../../../etc/passwd`

- After **Modification**

![Screenshot (592)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/aa0897fb-2fdc-4349-b01e-f0d93f0c5ff7)

![Screenshot (604)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/66b5c42e-921d-461b-8d5f-e1efd647e69d)

> SOLVED


***

# LAB - 2 

## File Path Traversal, traversal sequences blocked with absolute path bypass

- About

  - This lab contains a path traversal vulnerability in the display of product images.
  - The application blocks traversal sequences but treats the supplied filename as being relative to a default working directory.
  - To solve the lab, retrieve the contents of the `/etc/passwd` file.

**(a)** Intercept 

- Use Burp Suite to intercept and modify a request that fetches a product image.

**(b)** Modify

- Modify : `/etc/passwd`

- After **Modification**

![Screenshot (593)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/90326c70-5789-42da-931a-361e3dc19c54)

![Screenshot (603)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/b4a90745-d040-4dd1-a51b-0dfbc8174c3b)

> SOLVED


***

# LAB - 3

## File Path Traversal, traversal sequences stripped non-recursively

- About

  - This lab contains a path traversal vulnerability in the display of product images.
  - The application strips path traversal sequences from the user-supplied filename before using it.
  - To solve the lab, retrieve the contents of the `/etc/passwd` file.

**(a)** Intercept 

- Use Burp Suite to intercept and modify a request that fetches a product image.

**(b)** Modify

- Modify : `....//....//....//etc/passwd`

- After **Modification**

![Screenshot (594)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/a02a9d52-be15-49b9-a2b7-29e5e36407b4)

![Screenshot (602)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/284cfd96-c3ea-48b4-bd6a-2f538573f06d)

> SOLVED


***

# LAB - 4

## File Path Traversal, traversal sequences stripped with superfluous URL-decode

- About

  - This lab contains a path traversal vulnerability in the display of product images.
  - The application blocks input containing path traversal sequences. It then performs a URL-decode of the input before using it.
  - To solve the lab, retrieve the contents of the `/etc/passwd` file.

**(a)** Intercept 

- Use Burp Suite to intercept and modify a request that fetches a product image.

**(b)** Modify

- Modify : `..%252f..%252f..%252fetc/passwd`

- After **Modification**

![Screenshot (596)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/5bf1970e-2493-4b83-a2e2-aa74420d072e)

![Screenshot (601)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/615582e2-87d0-4c4c-b654-57a6e84611f7)

> SOLVED

***

# LAB - 5

## File Path Traversal, validation of start of path

- About
 
  - This lab contains a path traversal vulnerability in the display of product images.
  - The application transmits the full file path via a request parameter, and validates that the supplied path starts with the expected folder.
  - To solve the lab, retrieve the contents of the `/etc/passwd` file.

**(a)** Intercept 

- Use Burp Suite to intercept and modify a request that fetches a product image.

**(b)** Modify

- Modify : `/var/www/images/../../../etc/passwd`

- After **Modification**

![Screenshot (597)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/bface1a0-4c42-4ba1-a266-4a0f131000e0)

![Screenshot (600)](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/7b09d1f8-3d8f-4c9e-bde5-1f31d6cb65e7)

> SOLVED

***

# LAB - 6

## File Path Traversal, validation of file extension with null byte bypass

- About

  - This lab contains a path traversal vulnerability in the display of product images.
  - The application validates that the supplied filename ends with the expected file extension.
  - To solve the lab, retrieve the contents of the `/etc/passwd` file.

**(a)** Intercept 

- Use Burp Suite to intercept and modify a request that fetches a product image.

**(b)** Modify

- Modify : `../../../etc/passwd%00.png`

- After **Modification**

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/311bc810-96c7-4a64-bf09-2fe814587ede)

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/4ce08285-ff10-41de-a924-6344805a0f36)

> SOLVED





























