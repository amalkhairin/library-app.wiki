## Login

Now let’s start to login using starter account we have made in seed.rb. Use your API testing like Postman or anything else that you prefer. In this section I’m going to use Thunderclient, this tool is extension from Visual Studio Code. But it’s not different from other API testing tools. 

  * URL: [host domain]/login 
  * Method: POST

Input your email and password as authentication to get JWT token like picture below. After that copy the token and paste on your bearer Token. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/71450148/176943700-559baea3-8444-4e0d-a599-0d2dd21cd731.png" width=800>
</p>

## Sign up 

Now let’s create an account. Here’s URL and method.

* URL: [host domain]/users/
* Method: POST

Since our API for creating need parameters, there for to sending the data we need to transform the data into JSON, here’s example. By default if we don’t add role_id in JSON, it automatically set as  visitor or user. If you want added admin account, you can add `role_id = 1` in JSON.

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176944184-ed09de0e-a799-4f74-8a92-0d2292d61367.png" width=800>
</p>

## User Management 

Now, we have user accounts in database. Whether admin or visitor. Sometimes we need to modify our account information or even delete account. User management has basic features like CRUD (Create Read Update Delete). We’ve been creating an account, so we skip those part. 

> ### Read

Let’s gather all user from database. As usual, [login](https://github.com/amalkhairin/library-app/wiki/API-Usage-Guidelines/_edit#login) to your account whether it’s admin or user. After getting JWT token, don’t forget to add it to bearer.

* URL: [host domain]/users
* Method: GET

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176947593-da08bfc1-7fce-421c-b28b-64827fa67432.png" width=800>
</p>

Let’s send it. And as you can see screenshot above, we got several accounts with id. From here, we’ve been successful to gather all user accounts. But what if you want to find a specific account? Of course, you can find it by adding `/<specific id>` at the end of URL.

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176947774-bbd5a625-65f4-44f4-a84a-a2beaf8f7dcd.png" width=800>
</p>

You might think, what if we want to find specific account but we don’t know their Id? It can be stressful.  Sadly, for now, we still don’t have time to make that feature reminds the deadline is short and our members team has busy time with their college etc.

> ### Update

In this section, let’s add some information and modify email in user account. To modify accounts, this system only allows you and admin to modify your own account. Otherwise, you will get notice response that you only can modify your own account.

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176953420-f8b3a5bc-6f32-4128-99c6-f67b2a74e176.png" width=800>
</p>

* URL: [host domain]/users/[specific_id]
* Method: PUT/PATCH

As you can see, we’ll make changes on email address and fill some information. On the left side, there’s JSON format for data we will be send. Like I said before, user needs parameters user, that’s why we use JSON and not form. 

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176953968-f7ec38e0-d0f6-4dcf-9b88-ba76f42ae480.png" width=800>
</p>




