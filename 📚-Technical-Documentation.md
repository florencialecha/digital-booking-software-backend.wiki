## 🏛️ Architecture:
The project follows the Model-View-Controller (MVC) and Domain Driven Design (DDD) architectural patterns, facilitating clean and organized code for better scalability and maintainability. This choice of architecture allowed us to create a robust backend solution for our hotel reservation app.

## 🔗 Data Modeling:
Data modeling and entity relationships are thoroughly explained, including UML diagrams when necessary, to provide a clear understanding of the data structure. The data model is designed to efficiently store and manage reservation data, hotel information, and user details.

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
Spring Security is utilized to implement authentication and security, ensuring that the application is protected from unauthorized access. User registration, authentication, and authorization are implemented using JSON Web Tokens (JWT) to provide a secure and reliable user experience.