## 📚 Table of Contents:
- [🏛️ Architecture](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#%EF%B8%8F-architecture)
- [🔗 Data Modeling](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#-data-modeling)
- [🌐 REST API](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#-rest-api)
  - [General Functionality](#general-functionality)
    - [🔍 Search Products (Permit all)](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#-search-products-permit-all)
    - [🔐 Authentication (Permit all)](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#-authentication-permit-all)
    - [📅 Reservations (User Role)](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#-reservations-user-role)
    - [🏨 Product Management (Host Role)](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#-product-management-host-role)
    - [🎚️ Features Management (Admin Role)](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#%EF%B8%8F-features-management-admin-rol)
    - [📁 Categories Management (Admin Role)](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#-categories-management-admin-rol)
    - [🌎 Locations Management (Admin Role)](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#-locations-management-admin-rol)
- [🔒 Authentication and Security](https://github.com/florencialecha/digital-booking-software-backend/wiki/%F0%9F%93%9A-Technical-Documentation#-authentication-and-security)


## 🏛️ Architecture:

<p>
<img src="https://user-images.githubusercontent.com/106263642/232341617-625be4ca-401c-45f5-8705-af382169a200.png" align="left">

When it comes to capturing real-world information in our systems, there are generally two approaches:

📊 The data model, which consists of a set of related tables prioritizing structure and relationships between entities over business rules.

🌍 The domain model, an abstract representation of the real world (business logic) in objects that captures the essence of business rules and translates them into abstractions, generalizations, and entities rich in behavior.

To develop our software, our client requested the implementation of the Model-View-Controller (MVC) pattern. However, we found it more useful and scalable to take a Domain-Driven Design (DDD) approach.

🤝 This approach aims to understand and model the problem domain clearly and concisely, promoting collaboration between developers and domain experts to create software models that are easy to understand and maintain.

💡 One advantage of DDD is that it allows us to build models that accurately reflect the business rules of the domain, making our software more efficient and effective in problem-solving. Additionally, DDD helps us simplify system complexity and improve its scalability.

🔝 As such, we developed our persistence layer based on the domain model and then implemented it in the database using the Top-Down or CodeFirst approach. We organized our application in a distributed structure that separates the entry points of the application from each Bounded Context, which contains its corresponding modules and layers.
</p>

## 🔗 Data Modeling:
Data modeling and entity relationships are thoroughly explained, including UML diagrams when necessary, to provide a clear understanding of the data structure. The data model is designed to efficiently store and manage reservation data, hotel information, and user details.

![der-digitalbooking](https://user-images.githubusercontent.com/106263642/232343074-2a4ccb9f-d83f-4d74-8768-2d371b80c70d.png)

## 🌐 REST API:
The REST API's endpoints, HTTP methods, and available resources are documented, offering insights into the project's functionality. These endpoints enable the frontend to seamlessly interact with the backend, allowing users to search for hotels, book reservations, and manage their bookings.

  ### General Functionality:

*    ### 🔍 Search Products (Permit all):
      * GET /product/byCityAndDates/{cityName}/{checkIn}/{checkOut}
      * GET /product/byCity/{cityName}
      * GET /product/byCategory/{categoryId}
      * GET /product/random

*    ### 🔐 Authentication (Permit all):
      * POST /auth/register
      * POST /auth/login

*    ### 📅 Reservations (User Role):
      * POST /reserve
      * GET /reserve/byUserId

*    ### 🏨 Product Management (Host Role):
      * GET /product
      * GET /product/{id}
      * POST /product
      * PUT /product
      * GET /reserve/byProductId/{idProduct}

*    ### 🎚️ Features Management (Admin Rol):
      * GET /feature
      * POST /feature

*    ### 📁 Categories Management (Admin Rol):
      * GET /category
      * GET /category/{id}
      * POST /category
      * PUT /category
      * DELETE /category/{id}

   
*   ### 🌎 Locations Management (Admin Rol):
      * GET /country
      * POST /country

## 🔒 Authentication and Security:
Spring Security 6.0 is utilized to implement authentication and security, ensuring that the application is protected from unauthorized access. User registration, authentication, and authorization are implemented using JSON Web Tokens (JWT) to provide a secure and reliable user experience.