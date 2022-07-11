# Getting Started

This API is built by Ruby on Rails framework. We created a backend API to help people like you, who want to create a library App. We help you by backend side and you can focus on your frontend.

## Postman Link

For postman link, click [here](https://bit.ly/postman-BE-ED6) 

## ERD Database 

<p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/177024384-cae60714-297b-4953-8668-76fd355a474d.jpg" width=900><br>
   <b>ERD Database</b>
</p> 

  
## Before Start

   Before using our API, there are some important things you should know. Our API is built based on Ruby language. We’re using framework Rails to create this API. So, before using this API, make sure in your computer installed Ruby first and then install Ruby framework Rails. 

   > <b>Requirements:</b>

   •	[Download Ruby](https://www.ruby-lang.org/en/) => choose version 3.X and above, since we’re using ruby version 3 
   
   •	[Install Rails framework](https://guides.rubyonrails.org/getting_started.html#creating-a-new-rails-project-installing-rails) 
   
   •	[SQLite](https://www.sqlite.org/index.html)

   After installing all requirements, you can continue to download or clone the project from the repository. After that, continue to Setup API.

## Setup API

> <b>Install Gem</b>

  Open your editor and open the project. After that, go to Gemfile. In here, there are [gems](https://guides.rubygems.org/what-is-a-gem/) that we need in this API. Open your terminal/CMD and go to the project directory. Type `bundle install` on your terminal/CMD. Before type the command, for Windows environment, delete `platforms: %i[ mingw mswin x64_mingw jruby ]` on `gem tzinfo-data` line,  since Windows doesn’t include zoneinfo files. Wait until all gem installed. After this, you should be fine and can continue to the next step.

  <p align="center">
   <img src="https://user-images.githubusercontent.com/71450148/176940302-f1e7a364-fe1e-4409-a356-98dd1aa13c73.png" width=800><br>
   <b>Remove platform</b>
  </p>


> <b>Setup database</b>

  In this section, you’re will set up database data by default data via `db/seed.rb`.  First, type `rails db:migrate` then type `rails db:seed` on your terminal and wait until done. 

  Open seed.rb in db directory. You will see some example data as data starter. You can modify as you need. 

  <p align="center">
      <img src="https://user-images.githubusercontent.com/71450148/176939727-7f20a04d-0ced-443c-a2b6-ae0052f227ee.png" width=800><br>
      <b>Seed.rb</b>
  </p>

  If you have already data with the same id, it can be a conflict. Try to clean all data to make sure it can go right. You can clean all data by uncomment the list like this picture below. 

  <p align="center">
      <img src="https://user-images.githubusercontent.com/71450148/176940582-de069be1-7119-4faa-9843-d2466bbd4adc.png" width=800><br>
      <b>Delete all data from specific table using seed.rb</b>
  </p>

  Then, comment this data

  <p align="center">
      <img src="https://user-images.githubusercontent.com/71450148/176941040-bbc5ce9d-5a33-4cf3-872d-6b049de55103.png" width=800><br>
      <b>Uncomment the seed data</b>
  </p>

  Type `rails db:seed` again to run this seed. That’s it. You’re done setting up starter data. Next step is let’s run this app by typing `rails s`. 

  <p align="center">
      <img src="https://user-images.githubusercontent.com/71450148/176941844-dad4d9b0-3067-47f0-950e-f2a03ef052e6.png" width=800>
  </p>

  If in your terminal showing like picture above, try copy the URL and paste to your browser. If it’s showing like picture below, then you good to go.

  <p align="center">
      <img src="https://user-images.githubusercontent.com/71450148/176942250-f4757253-0980-46d2-8f5e-5bd097651018.png" width=800><br>
      <b>Landing page of rails</b>
  </p>

