# LAB - 1  
## SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

  - To solve the lab, perform an **SQL injection attack** that causes the application to display one or more unreleased products.

**(a)** Tech Gifts Page :

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/ac4bde7f-6754-41c9-8702-db68b2fd7a66)

**(b)** Add to the URL : 

  - `+OR+1=1--` 

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/576adc13-7138-4f98-86e7-ed833ac07a8b)

***


# LAB - 2 
## SQL injection vulnerability allowing login bypass

  - To solve the lab, perform an **SQL injection attack** that logs in to the application as the `administrator` user.

**(a)** Log-IN :
  - UserName : `administrator`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/cdd5aa56-04d9-4c16-8feb-bd7976e9596c)

**(b)** Logs in to the application as the `administrator` user.

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/99d37517-a17a-42bb-aa1c-42242a0b3caa)

***


# LAB - 3 
## SQL injection attack, querying the database type and version on Oracle

  - This lab contains a [SQL injection](https://portswigger.net/web-security/sql-injection) vulnerability in the product category filter. 
  - You can use a UNION attack to retrieve the results from an injected query.
  - To solve the lab, display the database version string.

- The first step of such an attack is to determine the number of columns that are being returned by the query. You will then use this technique in subsequent labs to construct the full attack.

- To solve the lab, determine the number of columns returned by the query by performing a SQL injection UNION attack that returns an additional row containing null values.

**(a)** Category - PETS :

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/85dbabec-a84c-418b-9315-f6aa2a9baaa0)

**(b)** Using one and two null values will gives us Internal Server Error due to non-matching of null values with number of columns.
  - `category='Pets'+union+select+null,null,.....<No of null occurences> --`
  - `category=Pets+union+select+null--`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/97d1e483-027f-4961-87b8-8561c85a6adc)

**(c)** Using third null will match the number of columns : 
  - `category=Pets+union+select+null,null,null--`

![image](https://github.com/NANDITHA90/PortSwigger-LABS/assets/85455463/1e8ec85a-3832-4355-bc21-1600d33840a9)
