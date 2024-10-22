# App Architecture


## Architecture Explanation

### MVVM (Model-View-ViewModel)

The MVVM (Model-View-ViewModel) architecture separates the user interface logic (View) from the business logic (Model) through an intermediary called ViewModel. The Model contains the application logic and data, the ViewModel acts as a bridge between the Model and the View, handling the presentation logic, and the View is responsible for displaying the data and capturing user interactions. In this architecture, the ViewModel exposes the data and commands needed for the user interface, allowing the View to automatically bind them through data binding mechanisms.

![MVVM_](https://github.com/user-attachments/assets/4dbd9ee0-edc5-4506-aa62-0c67880b7e3e)


## Patterns & Styles

### Singleton

### Observer

The Observer pattern is reflected in MVVM when the View subscribes to changes in the ViewModel. When the ViewModel's data changes, the View is automatically updated, thanks to data binding and change notifications issued by the ViewModel. This creates a reactive relationship between the View and the ViewModel, where the View "observes" the state of the ViewModel and reacts to any changes without the need for manual intervention, following the principle of reactivity that characterizes the Observer pattern.

## App Architecture

### Deployment Diagram

![Diagrama en blanco (1)](https://github.com/user-attachments/assets/d725f14c-9fba-4678-9444-1dd339f38f2d)


The way the flow works is: From the users device the app will be executed. The first step for the user is to login/sign in, in other words, authenticate using authentication system. Once the user is authorized, it will be available for him the Views that compose the app. Base on the user’s role some views will be displayed or not. Once the user arrives to any view and performs any trigger action, the view model (which has the logic) will interact him the user in order to deliver the service. During that process the views will be updated thanks to the Observable pattern, which allows viewmodels to communicate with views without giving any chances to any view to know something about the viewmodel. The viewmodel will use the model to instance the different objects and create value with them, which is, deliver the service. In all the steps to deliver the service, if the user entered any information by forms or just any action (app data such as clicks, time, ect), data can be stored into API with Strapi.

### Class Diagram

![image](https://github.com/user-attachments/assets/c50f80fa-5679-4045-ae9e-519a55fcb610)


## Strapi Class Definition

### Business

![Captura de pantalla 2024-10-21 a las 9 39 09 p  m](https://github.com/user-attachments/assets/d610a328-d389-4b30-ba3f-274ef5805611)


### Comment

![Captura de pantalla 2024-10-21 a las 9 39 34 p  m](https://github.com/user-attachments/assets/51f4fbd6-c9d0-43eb-98d5-9caea265fa5b)

### Employee

![Captura de pantalla 2024-10-21 a las 9 39 53 p  m](https://github.com/user-attachments/assets/5b6e13f7-8690-4afd-91c5-b43cb4ca1736)

### Invoice

![Captura de pantalla 2024-10-21 a las 9 40 25 p  m](https://github.com/user-attachments/assets/854873be-15e2-469b-8e1c-5238cc07a312)

### Reservation

![Captura de pantalla 2024-10-21 a las 9 40 40 p  m](https://github.com/user-attachments/assets/2ae254ed-1648-47df-baab-b5f40b35344a)

### Service

![Captura de pantalla 2024-10-21 a las 9 40 57 p  m](https://github.com/user-attachments/assets/dd9e6ef2-1ac3-419e-a264-1397c148b135)

### User

![Captura de pantalla 2024-10-21 a las 9 41 11 p  m](https://github.com/user-attachments/assets/b44b98a5-3a70-42cb-b503-50e03b76a9ce)

### Roles Definition

There were roles defined for the app. The idea, is that some roles have an specific access to resources from the app, that way, any user cannot do whatever he wants. When roles are defined in Strapi each Class/ContentClass created has routes for petitions such as; Create, Edit, Delete, Get. Even though, some petitions to specific classes can be denied by admin of Strapi app. In this case, these are the three roles defined for the app:

![Captura de pantalla 2024-10-08 a las 1 32 03 a  m](https://github.com/user-attachments/assets/3d31b3f4-b65f-46a7-a526-67629ee06f48)

Now the permissions given to each role based on the app needs:

- businessAdmin
  - Business: Create, Edit, Delete, Get
  - Service: Create, Edit, Delete, Get
  - Comment: Get
  - Employee: Create, Edit, Delete, Get
  - Invoice: Get
  - Reservation: Delete, Get 
  - User: Delete/me, Get/me

- client
  - Business: Get
  - Service: Get
  - Comment: Create, Edit, Delete, Get
  - Employee: Get
  - Invoice: Create, Get
  - Reservation: Create, Edit, Delete, Get. //edit not implemented yet
  - User: Delete/me, Get/me

- public
  - Business: Get
  - Service: Get
  - Comment: Get
  - Employee: Get
  - Invoice: Get
  - Reservation: Get
  - User: Create

### Assets Deployment

Images and icons are deployed locally in 'Media Library', which is a service provided by strapi. That way the images are locally accessible while Strapi service is running.

![Captura de pantalla 2024-10-08 a las 1 34 21 a  m](https://github.com/user-attachments/assets/eafcf0fe-f40a-4733-a673-3fe0e7e3aa64)


