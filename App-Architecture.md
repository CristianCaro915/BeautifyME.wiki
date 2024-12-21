# App Architecture


## Architecture Explanation

### MVVM (Model-View-ViewModel)

The MVVM (Model-View-ViewModel) architecture separates the user interface logic (View) from the business logic (Model) through an intermediary called ViewModel. The Model contains the application logic and data, the ViewModel acts as a bridge between the Model and the View, handling the presentation logic, and the View is responsible for displaying the data and capturing user interactions. In this architecture, the ViewModel exposes the data and commands needed for the user interface, allowing the View to automatically bind them through data binding mechanisms.

* Model: Represents the business logic, data, and any interaction with external services (such as databases or APIs). The Model has no knowledge of the user interface or how the data is represented.
* View: This is the graphical interface with which the user interacts. It represents the data provided by the ViewModel and reflects any changes to it. The View is "passive," meaning it should not contain business or data manipulation logic.
* ViewModel: This acts as an intermediary between the View and the Model. It contains the presentation logic, formats the data so that the View can display it, and handles events from the View (such as user actions). The ViewModel has no direct reference to the View, allowing for easy unit testing without the need for a graphical interface.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4dbd9ee0-edc5-4506-aa62-0c67880b7e3e" alt="MVVM in theory" />
</p>

* View aware of ViewModel: The View observes changes in the ViewModel. When an observable property in the ViewModel changes, the View is automatically updated to reflect those changes.
* ViewModel aware of Model: The ViewModel is responsible for managing the application's data and therefore interacts directly with the Model to obtain or manipulate data. However, the Model is not aware of the ViewModel, maintaining a clear separation of responsibilities.
* Model unaware of ViewModel and View: The Model is completely independent of the UI logic. It only provides data and executes business logic, but has no reference or dependency to the ViewModel or View.

The way it can be shown in BeautifyMe is based on the folders and logic management. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/1152cf04-6f25-41bb-a3f3-427fb802836d" alt="MVVM in practice" width="300" />
</p>


## Patterns & Styles

### Singleton

The Singleton design pattern ensures that a class has a single instance and provides a global access point to it. This is useful when you need to control access to a shared resource, such as a database connection or application configuration. By using this pattern, you avoid creating multiple instances, thus ensuring that all parts of your application work with the same instance and maintain a consistent state.

```
class SessionManager: ObservableObject {
    // Atributes for the class
    
    // Shared instance of session manager
    static let shared = SessionManager()
    
    // Singleton
    private init() {}
```
The session manager contains the information of the user in session. That way, every time a user logsIn or SignsIn, the session manager updates it attributes to keep track of the user data and role. Based on the role the user can perform different actions in the app and has access to different features. For example, a client cannot create businesses but a business owner can. Continuing with the singleton, the usage of private init allows the app to just instantiate the class once, which means, no other object from the class session manager will be created in the whole app lifecycle.  


### Observer

The Observer pattern is reflected in MVVM when the View subscribes to changes in the ViewModel. When the ViewModel's data changes, the View is automatically updated, thanks to data binding and change notifications issued by the ViewModel. This creates a reactive relationship between the View and the ViewModel, where the View "observes" the state of the ViewModel and reacts to any changes without the need for manual intervention, following the principle of reactivity that characterizes the Observer pattern.

The way it works is that a viewmodel needs to have Published attributes and be an ObservableObject for the view to react on time once those attributes change. In this case, there is a viewmodel which will manage a list of services of type Service and businesses of type Business. The idea is to fetch the data to fill those list in the viewmodel and set a view to display those objects. The view model can be defined as:
```
class ExampleVM: ObservableObject {
    @Published var services: [Service] = []
    @Published var businesses: [Business] = []

    // Methods such as fecthBusinesses or fetchServices 
```
Then, a view is needed to display some information about the lists of objects (businesses and services). First, the view must observe the viewmodel created before to know where to be looking in order to react. Second, the view needs to show 
```
struct HomeView: View {
    // Attributes
    @StateObject private var viewModel = ExampleVM()
    
    // View Definition 
    var body: some View {

        // Show the name of the first business
        Text(viewmodel.businesses[0].name)
        
        // Show the name of each service from the viewmodel list of services
        ForEach(viewModel.services, id: \.self) { service in
            Text(service.name)
        }
    }
}
```
In this case, the Text elements have an specific content that comes from the viewmodel defined earlier. Even though, if the content of the list of businesses and/or services changes because a new fetch was activated by any user action (like a click on a button) then, the view will be updated. The viewmodel was defined as an StateObject, which is a type of property that ensures that an instance of a ViewModel or other observable object remains alive and managed by SwiftUI throughout the lifecycle of the view.

### Factory

The Factory pattern is used to flexibly create objects without exposing the instantiation process to the client. The ViewModel handles the creation of Location and MKPlacemark objects within its methods. The ViewModel instantiates Location (a custom object) from the data obtained from the search. Additionally, it creates MKPlacemark in the getDestinationRoute() method to represent the source and destination location.

```
func getDestinationRoute(from userLocation: CLLocationCoordinate2D, to destination:CLLocationCoordinate2D,
                             completion: @escaping(MKRoute)-> Void){
        let userPlaceMark = MKPlacemark(coordinate: userLocation)
        let destinationPlaceMark = MKPlacemark(coordinate: destination)
        let request = MKDirections.Request()
        request.source = MKMapItem(placemark: userPlaceMark)
        request.destination = MKMapItem(placemark: destinationPlaceMark)
        ...
        }
    }
```


In the selectLocation() method when creating a new Location instance and in getDestinationRoute() when creating an MKPlacemark to represent locations.

```
func selectLocation(_ location:MKLocalSearchCompletion){
        locationSearch(forLocalSearchCompletion: location){response, error in
            if let error = error{
                print("DEBUG: Location search failed with error \(error.localizedDescription)")
                self.locationError = true
                return //because we wanna go out the function
            } else { self.locationError = false }
            guard let item = response?.mapItems.first //map item where we can get coords
            else {return}
            ...
            let coordinate = item.placemark.coordinate
            self.selectedLocation = Location(title: location.title, coordinate: coordinate) //save value
            ...
        }
    }
```

### Strategy

The Strategy pattern allows you to change the behavior of a class at runtime. In this case, you could say that it is being applied implicitly, as the ViewModel selects different strategies for finding locations and getting directions depending on the data and user interactions.

In the selectLocation() and getDestinationRoute() methods, the ViewModel manages the behavior of finding locations and calculating routes, depending on conditions (for example, whether a location is selected or whether directions between two points are desired).

```
func getDestinationRoute(from userLocation: CLLocationCoordinate2D, to destination:CLLocationCoordinate2D,
                             completion: @escaping(MKRoute)-> Void){
        ...
        let directions = MKDirections(request: request)
        //API creates the route with the info of request
        directions.calculate{response, error in
            if let error = error{
                print("DEBUG: Failed to get directions with error \(error)")
                return //go out the function
            }
            guard let route = response?.routes.first else {return}//the first one is usually the fastest
            self.configureTime(with: route.expectedTravelTime)
            print("DEBUG: The route for this travel is: \(route.steps)")
            for step in route.steps{
                if step.instructions != "" && step.instructions != " "{
                    print("DEBUG: Instruction: \(step.instructions)")
                    self.instructions.append(step.instructions)
                }
            }
            //print("DEBUG: Final instructions list: \(self.instructions)")
            completion(route)
        }
    }
```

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
  - Invoice: Create, Edit, Delete, Get
  - Reservation: Edit, Delete, Get
  - User: Delete/me, Edit/me, Get/me

- client
  - Business: Get
  - Service: Get
  - Comment: Create, Edit, Delete, Get
  - Employee: Get
  - Invoice: Get
  - Reservation: Create, Edit, Delete, Get
  - User: Delete/me, Edit/me, Get/me

- public
  - Business: Get
  - Service: Get
  - Comment: Get
  - Employee: Get
  - Invoice: Get
  - Reservation: Get
  - User: Create

### Assets Deployment

Images and icons are deployed locally in 'Media Library', which is a service provided by strapi. That way the images are locally accessible while Strapi service is running. That way, the URLs related to the instances of a class only exists in strapi.

![Captura de pantalla 2024-10-08 a las 1 34 21 a  m](https://github.com/user-attachments/assets/eafcf0fe-f40a-4733-a673-3fe0e7e3aa64)


