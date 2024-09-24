# Design API with Strapi


## Architecture 

The way the flow works is: From the users device the app will be executed. The first step for the user is to login/sign in, in other words, authenticate using authentication system. Once the user is authorized, it will be available for him the Views that compose the app. Base on the user’s role some views will be displayed or not. Once the user arrives to any view and performs any trigger action, the view model (which has the logic) will interact him the user in order to deliver the service. During that process the views will be updated thanks to the Observable pattern, which allows viewmodels to communicate with views without giving any chances to any view to know something about the viewmodel. The viewmodel will use the model to instance the different objects and create value with them, which is, deliver the service. In all the steps to deliver the service, if the user entered any information by forms or just any action (app data such as clicks, time, ect), data can be stored into API with Strapi.

## Strapi configuration