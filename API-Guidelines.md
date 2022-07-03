## Login

Now let’s start to login using the starter account we have made in seed.rb. Use your API testing like Postman or anything else that you prefer. In this section I’m going to use Thunderclient, this tool is extension from Visual Studio Code. But it’s not different from other API testing tools. 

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

Since our API for creating need parameters, there for to sending the data we need to transform the data into JSON, here’s example. By default, if we don’t add role_id in JSON, it automatically set as visitor or user. If you want to add an admin account, you can add `role_id = 1` in JSON.

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176944184-ed09de0e-a799-4f74-8a92-0d2292d61367.png" width=800>
</p>

## User Management 

Now, we have user accounts in the database. Whether admin or visitor. Sometimes we need to modify our account information or even delete our account. User management has basic features like CRUD (Create Read Update Delete). We’ve been creating an account, so we skipped those parts. 

> Read

Let’s gather all the users from the database. As usual, [login](https://github.com/amalkhairin/library-app/wiki/API-Usage-Guidelines/_edit#login) to your account whether it’s admin or user. After getting JWT token, don’t forget to add it to bearer.

* URL: [host domain]/users
* Method: GET

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176947593-da08bfc1-7fce-421c-b28b-64827fa67432.png" width=800>
</p>

Let’s send it. And as you can see screenshot above, we got several accounts with id. From here, we’ve been successful in gathering all user accounts. But what if you want to find a specific account? Of course, you can find it by adding `/<specific id>` at the end of URL.

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176947774-bbd5a625-65f4-44f4-a84a-a2beaf8f7dcd.png" width=800>
</p>

You might think, what if we want to find a specific account but we don’t know their Id? It can be stressful.  Sadly, for now, we still don’t have time to make that feature reminds the deadline is short and our team members have busy time with their college etc.

> Update

In this section, let’s add some information and modify email in user account. To modify accounts, this system only allows you and admin to modify your own account. Otherwise, you will get notice response that you only can modify your own account.

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176953420-f8b3a5bc-6f32-4128-99c6-f67b2a74e176.png" width=800>
</p>

* URL: [host domain]/users/[specific_id]
* Method: PUT/PATCH

As you can see, we’ll make changes to email address and fill in some information. On the left side, there’s JSON format for data we will be send. Like I said before, user needs parameters user, that’s why we use JSON and not form. 

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176953968-f7ec38e0-d0f6-4dcf-9b88-ba76f42ae480.png" width=800>
</p>

> Delete

The last feature in User Management is Delete account. It’s simple as another feature. You just use the same URL with the id of user at the end of URL.
* URL: [host domain]/users/[specific_id]
* Method: DELETE

Here is an example, we have user with id is 3. We will delete it by sending request via URL with specific id and DELETE method. Same as Update, we are only able delete our own account. We can’t delete another account except admin. 

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176979298-f0311912-6ebf-4985-90e8-a2a716d0f346.png" width=800>
</p>

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176979522-48c01d54-cd02-4fd0-8817-42c895610649.png" width=800><br>
   <b>Response if you try delete someone account</b>
</p>


## Book Category 

Now after we create accounts, we now able play with API. First, let’s begin with book category. You might wonder why book category first? It’s because, we separated categories from books table. That’s why we need create categories first.

> Create

To create categories, there’s simple way. Here’s requirement:
* URL: [host domain]/categories
* Method: POST

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177000413-fcec950d-b920-4f46-aab5-c54cd998a3ba.png" width=800><br>
   <b>Create Category</b>
</p>

> Read

Same things as create, to get all categories, use same URL but with get methods. And for specific categories, add categories id at the end of URL.
* Get all URL: [host domain]/categories
* Get specific URL: [domain name]/categories/[category_id]
* Method: GET

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023076-30fa0dea-b605-495a-a6f9-1205aad3f803.png" width=800><br>
   <b>Get all categories</b>
</p>

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023095-c1f9fc56-9665-4cdd-bc62-54e7e74e22bf.png" width=800><br>
   <b>Get specific category</b>
</p>

> Update

Next is modify the categories. We just need change the method to PUT or PATCH to update the data.

* Get specific URL: [domain name]/categories/[category_id]
* Method: PUT or PATCH

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023142-61036c84-83ad-4da8-8f5f-5914612925e5.png" width=800><br>
   <b>Update specific category</b>
</p>

> Delete

To delete category, you can use same URL like update and get specific category.
* Delete specific URL: [domain name]/categories/[category_id]
* Method: DELETE 

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023182-27dae96c-f0aa-4186-8371-d7b5560cb038.png" width=800><br>
   <b>Delete category “sosial” with id = 7</b>
</p>

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023203-eda6ce72-fc09-40ee-b4fd-150edc096b06.png" width=800><br>
   <b>Delete successfully</b>
</p>

<p align="center"><b>Note: Only Admin can do CRUD operations on categories, meanwhile user/visitor only can read.</b></p>












