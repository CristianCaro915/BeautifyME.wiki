# Design API with Strapi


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


## Strapi configuration
