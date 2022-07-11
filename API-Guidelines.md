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

## Book Management

Now, we have categories. Let’s go to book management. All operation only available for Admin account. User only can read.

> Create

Let’s insert a book into the database. To create book, insert mandatory information like:

1. Deskripsi        6. Penulis

2. Penerbit         7. Jumlah Buku

3. Barcode          8. Is Available

4. ISBN             9. Categories Id

5. Judul

Here is the url and method we will use and example you can see down below.
* URL: [domain name]/buku 
* Method: POST

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023451-f46f7218-60bc-4afe-8a00-36b598265d95.png" width=800><br>
   <b>Add Book</b>
</p>

> Read

Same as usual, we use same URL but with different method. I’m sure you know what next. Yes, exactly Get method.
* Get all book URL: [domain name]/buku
* Get specific book URL: [domain name]/buku/[specific id] 
* Method: GET

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023494-b4b05c16-b999-4c96-962d-816305c0607c.png" width=800><br>
   <b>Get all book data</b>
</p>

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023515-6c2854b4-e475-48ee-9786-f3f2c09a54a5.png" width=800><br>
   <b>Get specific book data</b>
</p>

> Update

Now, let’s modify our book data. In this example, we will update some information of book “Sejarah Bahasa 5”. We will update the title into “Sejarah Bahasa SD Kelas 5”.
* Update specific book URL: [domain name]/buku/[specific id] 
* Method: PUT/PATCH

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023544-fc7f12b5-0c58-4326-af9d-55140c884746.png" width=800><br>
   <b>Update judul on book with id=2</b>
</p>

> Delete

Now, let’s delete the book we’ve been added. 
* Update specific book URL: [domain name]/buku/[specific id] 
* Method: DELETE

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023569-e46a4adf-7950-4b11-a112-5f599af604bd.png" width=800><br>
   <b>Delete book</b>
</p>

## Book Loan

After adding several books, let’s borrow some book to read. In this API, we design the borrower only can borrow maximum two books. 

> Create

Here is example for borrowing book. In generic, you can directly borrow book by sending in URL format below. But if you want in specific time, you must send the time when you borrow and return in JSON.

* URL: [domain name]/buku/[book_id]/peminjaman_buku
* Method: POST

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023616-f150a6b3-b64d-4891-9eed-a3c96e03dc74.png" width=800><br>
   <b>Borrow book</b>
</p>

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023634-2ecb50c9-1880-4c84-94de-0a66b3bf77a9.png" width=800><br>
   <b>Borrowing book in specific time</b>
</p>

> Read

Now, let’s see what books we’ve been borrowed.
* URL: [domain name]/peminjaman_buku/list/buku/[user_id]
* Method: GET

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023665-88d42139-cfd9-43c3-b230-3de3cc4d9ed0.png" width=800><br>
   <b>Read current borrowed book</b>
</p>

> Delete

In this operation, only admin can do this operation. Usually, if visitors returning books, admin will be delete their transactions.
* URL: [domain name]/user/[user_id]/peminjaman_buku/[transaction_id]
* Method: DELETE

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023705-97e59b91-51e2-4cb2-84ec-41602e1c6b1a.png" width=800><br>
   <b>Delete borrowed book or returning borrowed book</b>
</p>

## Book Reviews

After we borrow the book and return. Don’t forget to give review. It’s important to the writer to improve their work in the future. So, let’s begin with add review.

> Create

Let’s add review in our borrowed book

* URL: [domain name]/buku/[buku_id]/reviews
* Method: POST

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177036021-97ceb53f-4b6e-4d08-9be8-18873e57dc06.png" width=800><br>
   <b>Adding review</b>
</p>

> Read

Let’s see if our review has been added.
* URL: [domain name]/buku/[buku_id]/reviews
* Method: GET

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177036049-1991f781-deae-47c1-a341-9cd2e901e3aa.png" width=800><br>
   <b>Read review</b>
</p>

> Update

Let’s update our review based on our lasted review.
* URL: [domain name]/buku/[buku_id]/reviews/edit/[review_id]
* Method: PATCH

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177036095-5d518c50-0d87-4aa3-b573-b5c95a04ceb6.png" width=800><br>
   <b>Update review</b>
</p>

> Delete

Let’s try to delete our lasted review.
* URL: [domain name]/buku/[buku_id]/reviews/delete/[review_id]
* Method: DELETE 

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177036124-d59138a0-52cb-4008-bca2-704935671243.png" width=800><br>
   <b>Delete review</b>
</p>

## Announcement Categories

Now, let’s create an announcement to all visitors. Sometimes, we need to inform the visitors if we have something new, some not available books, etc. That’s why we added this feature. Since we make each announcement has its categories. Before we are adding announcements, we need to create categories first. 

> Create

Now, let’s begin with adding categories for announcements.

* URL: [host name]/announcement_categories
* Method: POST

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023766-793bf342-d6b1-4685-ad56-927fd3cf2d41.png" width=800><br>
   <b>Add categories for announcements</b>
</p>

> Read 

Let’s see if our categories has been added into the database.
* Get all categories URL: [host name]/announcement_categories
* Method: GET

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023809-ba603af4-5be8-407f-a95b-12f0cbccf452.png" width=800><br>
   <b>Read all categories for announcements</b>
</p>

> Update

Now, let’s modify the data of announcements category.
* URL: [host name]/announcement_categories/[specific id]
* Method: PUT/PATCH

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023834-a7e102cf-43b6-4c6b-9bf9-772162af0f97.png" width=800><br>
   <b>Modify category name</b>
</p>

> Delete

Finally, the last operation, DELETE. Let’s delete the latest category.
* URL: [host name]/announcement_categories/[specific id]
* Method: DELETE

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023878-50842b1e-5f0b-4f55-a1dd-e8ad494598b2.png" width=800><br>
   <b>DELETE category</b>
</p>

<p align="center"><b>Note: Only admin can do all announcements operations</b></p>

## Announcements 

Finally, we’ve been created categories. Now, let’s jump into announcements operation.

> Create

To create announcements, we need title and description.
* URL: [host name]/announcements
* Method: POST

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023929-7b8a76ce-f27b-4a4a-901c-ce4c8f5ab70f.png" width=800><br>
   <b>Adding announcement</b>
</p>

> Read

Now, let’s see if our data has been added into the database.
* URL: [host name]/announcements/[specific id]
* Method: GET

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023948-d2033106-adac-454d-ac42-8549c33e8372.png" width=800><br>
   <b>Read announcement</b>
</p>

> Update

Here’s the example of modify the announcement.
* URL: [host name]/announcements/[specific id]
* Method: PUT/PATCH

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177023976-4f57551c-ef69-4d0d-b511-6fbb73cbf0a4.png" width=800><br>
   <b>Update announcement</b>
</p>

> Delete

Well, we finally arrive in delete operation. Here is example of delete announcement.
* URL: [host name]/announcements/[specific id]
* Method: DELETE

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177024020-a99fbde8-119b-44ff-ae50-4220aaf18b9a.png" width=800><br>
   <b>Delete announcement</b>
</p>
















