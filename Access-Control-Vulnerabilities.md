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
