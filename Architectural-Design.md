**ARCHITECTURAL DESIGN PATTERN(MVC)**
 
The Second-Hand Marketplace Management System (SHMMS) has been developed using the Model–View–Controller (MVC) architectural pattern. Employing MVC enables SHMMS to maintain a clear separation between user interface, business logic, and data management, supporting modular development and making system maintenance more manageable.
 

Overview

The MVC architecture divides the application into three interconnected layers: Model, View, and Controller. Each layer performs distinct roles, allowing developers to handle business logic, data processing, and user interface independently. This design ensures that updates to one layer (such as database changes or UI redesign) do not disrupt the others.
 

Components


Model:

The Model layer represents the data and the logic that governs access and modification of this data. It is directly connected to the database and performs operations such as creating, reading, updating, and deleting records.
Each entity—User, Product, Category, CartItem, Order, Payment, Conversation, and Chat—directly corresponds to its own database table in the relational schema. Each of these corresponds to database tables defined in the relational schema. The Model ensures data consistency and encapsulates the application's core business rules.
 

View:

The View layer handles presentation logic, displaying the data received from the Controller as structured and user-centric UI components.
In SHMMS, Views are constructed using PHP-based templating and static HTML, rendering product listings, user profile interfaces, order detail panels, and chat modules. This layer ensures intuitive user navigation and seamless platform interaction.


Controller:

The Controller acts as an intermediary between the Model and the View. It processes user requests, performs validation, invokes the necessary Model operations, and selects the appropriate View to render the response.
In SHMMS, controllers such as AuthController, ProductController, OrderController, and AdminController manage actions like registration, login, product management, order processing, and user verification.
 

Advantages of the MVC Architecture:

● Separation of Concerns: The Model, View, and Controller layers each have distinct responsibilities, which simplifies maintenance and enhances code organization.

● Reusability: Components such as authentication, navigation, and layout templates can be reused across modules.

● Scalability: The modular structure of MVC facilitates the integration of additional features, such as a bidding system or delivery tracking, allowing for easy expansion.

● Parallel Development: Multiple developers can work simultaneously on different layers (front-end, back-end, and database).

● Security and Consistency: Centralized control within controllers enforces uniform validation, access control, and error handling throughout the application.
