# Documentation Libary APP
  
 This API is build by Ruby on Rails framework. We created a backend API to help people like you who want to create a library App.
  
  
> ## Feature:
* ### Users Management
  
  Before using this API, we need a superuser account or known as admin. We've prepared an admin account. You can find it on db/seed.rb. You can change the admin user whatever you want. You can also create another admin account by JSON. It's up to you. For your information,key point setting-up admin is on "role_id". "1" means for admin and "2" means for user. For more information, you can see schema on "db/schema.rb" to see users model schema.

* ### User Login/Sign up

  Let's begin with creating user accounts. By default, creating user in our API will set as user not an Admin. We don't provide any method to create
* ### Books Booking
  This is a basic feature to do CRUD with booking books in your library. Let's start by creating a booking.
  
  ### Create
  
  Url for create: { domain_name }/peminjaman_bukus with POST method
  
  For example:

      POST  http://127.0.0.1:3000/peminjaman_bukus

  You can send data by JSON format, and here's the required information:
  
    
      {

        "id_buku": integer,

        "jadwal_pinjam": datetime,

        "jadwal_kembali": datetime,

        "status": either "booked", "booked up", "available", "not available", "returning",

        "user": for now, string data type 
      }

  Example

      {

        "id_buku": 1,

        "jadwal_pinjam":"2022-01-01",

        "jadwal_kembali":"2022-01-02",

        "status":"booked",

        "user":"eko"

      }
  > ### Read
  To get all the list of booking information use GET method with same url
  
      GET  { domain_name }/peminjaman_bukus  
 
  ![image](https://user-images.githubusercontent.com/71450148/173860649-bbdd0b93-1428-4bab-9797-6682370993ad.png)

  To get specific book

      GET { domain name }/peminjaman_bukus/{ book id }
  
  ![image](https://user-images.githubusercontent.com/71450148/173864138-1fa20701-9ee6-412f-95a1-d24194f66663.png)

  > ### Update

  To update the info, it's easy as create. We just need to pass the requirements information but with additional id from book, so you may need to see first.

      > PUT or PATCH { domain_name }/peminjaman_bukus/{book id} 


  ![image](https://user-images.githubusercontent.com/71450148/173861845-5833be61-8528-43a3-acfc-461ef50b9515.png)


  ![image](https://user-images.githubusercontent.com/71450148/173861968-5876f60b-caf4-4839-8658-4c6b6c3a3323.png)

  > ### Delete

  The last thing, of course delete feature. What's an API without this feature? 😁

      > DELETE { domain_name }/peminjaman_bukus/{book id}
 
  ![image](https://user-images.githubusercontent.com/71450148/173863666-ce2eefff-7bd6-48f4-87c2-655aa73223cc.png)

  ![image](https://user-images.githubusercontent.com/71450148/173864332-3fd12b3d-8204-4e41-aefb-baba35853e38.png)


  


* ### Book Categories CRUD
  
  To Create Book Categories 
      
      > POST { domain_name }/categories 
    
  ![image](https://user-images.githubusercontent.com/71450148/175038460-488b1681-9e50-4474-bff5-ceb65e467e56.png)

  To Get all Book Categories

      > GET { domain_name }/categories

  ![image](https://user-images.githubusercontent.com/71450148/175040275-06a7605b-ce68-47fe-8e98-07ecac8844dc.png)

  To Get specific categories

      > Get { domain_name }/categories/{id_categories}

  ![image](https://user-images.githubusercontent.com/71450148/175040393-870422ce-927e-443b-9054-a30bb5ad55f0.png)

  To Update specific categories
      
      > PUT/PATCH { domain_name }/categories/{id_categories}

  ![image](https://user-images.githubusercontent.com/71450148/175041324-ff087e81-84c9-4417-b011-f25e8a409470.png)

  To Delete specific categories
 
      > DELETE { domain_name }/categories/{id_categories}

  ![image](https://user-images.githubusercontent.com/71450148/175040794-9ed28824-9850-4324-b300-c9e7c8f8f896.png)

  ![image](https://user-images.githubusercontent.com/71450148/175040817-93586104-b68c-4405-bb96-0c4d5ad68302.png)



* ### See The Review of Books
