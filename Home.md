# Documentation Libary APP

> ## Feature:
* ### Users Management
* ### User Login/Sign up
* ### Books Booking
  This is a basic feature to do CRUD with booking books in your library. Let's start by creating a booking.
  > Create
  
  Url for create: domain_name/peminjaman_bukus with POST method
  
  For example:

      > POST  http://127.0.0.1:3000/peminjaman_bukus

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

  To get list of booking information use GET method with same url
  
  > GET  http://127.0.0.1:3000/peminjaman_bukus  
 




* ### See The Review of Books
* ### Search Book Category 
