# Monkey Testing

Monkey testing is a type of automated, random testing where the application is subjected to a series of random inputs, gestures, and events to simulate unexpected user behavior. These tests are typically performed without a predefined script or specific test cases, making them more unpredictable. With tools like [xcmonkey](https://github.com/testableapple/xcmonkey), monkey testing is automated, enabling developers to rapidly run these tests without manual intervention. The randomness of the test inputs allows the system to be tested under various unanticipated conditions, which can help identify issues or crashes that might not be found during regular scripted testing.

The primary reason for conducting monkey tests is to uncover potential bugs and crashes that could occur from unexpected or erratic user actions. By simulating random inputs, monkey testing helps developers assess how the application behaves when subjected to unusual interactions. This type of testing is valuable for identifying edge cases, performance issues, and other vulnerabilities that might not be anticipated through more structured test cases. Although not focused on checking specific functionalities, monkey testing can provide insight into the overall stability and robustness of the application.

To use [xcmonkey](https://github.com/testableapple/xcmonkey), it needs to be installed in the project. xcmonkey will run on different devices and it includes multiple types of actions such as; click, swap, tap, etc.. in different directions/locations. Those locations are referenced as X,Y coordinates and if the action lasts some specific time it will be referenced too. 

* Static move example: 

```
12:44:23.203: Tap: {
  "x": 53,
  "y": 749
}
```

* Non-static move example:

```
12:44:24.355: Press (1.2s): {
  "x": 143,
  "y": 323
}
```

To know which devices can be tested excute:

```
xcrun simctl list
```

The last command will show a list of all the devices allowed by xcmonkey to be tested but locally not all those devices are available, so to list the devices available:

```
idb list-targets
```

The devices shown must have an 'activated' status, if not please active each device manually using this command and the device ID:

```
idb boot “device id”
```

Replace “device id” which the real ID of the device.

Once all these steps were followed, it is possible to run the monkey test. Open the app in Xcode and run the app before to make sure everything works correctly and there are no errors. After that, please replace the values needed and execute the following command:

```
xcmonkey test --event-count 100 --bundle-id "com.Proyect.BeautifyMe" --udid "C3EA3293-49FE-4F0E-9041-0BB5CFEB37EC"
```

* Event count: Number of random actions to generate
* BundleId: Bundle ID defined on the Xcode platform to identify the app
* udid: ID of the device that will be tested

# Unit Testing

Unit testing involves testing individual components or functions of a software application in isolation to ensure they work as expected. The tests can be classified into different types, such as black-box testing, where the internal structure of the component is not known, and white-box testing, which involves testing with knowledge of the internal logic and structure. The primary reason for unit testing is to detect bugs early in the development cycle and to verify that each component meets the acceptance criteria defined in [user stories](List-of-User-Stories), ensuring the functionality aligns with the requirements.

# Components Testing

Component testing focuses on verifying the interactions between different objects or classes within an application. By creating objects from different classes and testing their relationships, developers can observe how changes in one object might affect others, especially when these objects are interconnected. This type of testing ensures that the components work together as expected and helps identify issues related to object dependencies and communication. The relations were defined in the [class diagram](https://github.com/CristianCaro915/BeautifyME/wiki/App-Architecture#class-diagram).

# End to End Testing

End-to-end testing involves testing the entire system, from the front end to the back end, to verify that all components and processes work together as expected. The goal of end-to-end testing is to simulate real user scenarios and ensure that the application functions correctly across all layers, including user interfaces, databases, and third-party integrations. This type of testing helps identify integration issues and ensures that the system as a whole meets the business requirements and performs well in real-world conditions.

End-to-end testing can be complex and time-consuming, as it requires simulating real user actions to verify that all components of an application work together as intended. These tests involve replicating the flow of typical user interactions, including navigation, data input, and interaction with backend services, which makes them thorough in assessing the functionality of features and user stories in real-world scenarios. While end-to-end tests are valuable for confirming that the core functionalities of the app are working as expected, they don't always catch every bug. The complexity of the testing process, which covers multiple layers of the application, means that it can take significant time to execute and analyze, making it challenging to identify every possible error. Therefore, while end-to-end tests are crucial for verifying the overall user experience, they are often best supplemented with other types of testing to ensure comprehensive coverage and bug detection.

# UI Testing

UI testing focuses on evaluating the visual and interactive elements of an application to ensure that the user interface meets design specifications and accessibility standards. During these tests, the initial design phases are carefully reviewed, including elements such as the type of text, button sizes, spacing between text and visual objects, and color choices. These elements are evaluated for clarity, consistency, and overall user experience. Some of those elements were defined in the design thinking section [Prototype](https://github.com/CristianCaro915/BeautifyME/wiki/Design-Thinking#development-3). Other examples are, the readability of the text, the adequacy of button sizes for ease of interaction, and the alignment of visual components are all critical to ensuring a positive user experience, especially in diverse user environments.

In addition to the visual design, UI testing also emphasizes accessibility features based on [Apple’s accessibility guidelines](https://developer.apple.com/design/human-interface-guidelines/accessibility#Best-practices). This includes evaluating the use of appropriate color schemes for colorblind users, ensuring that labels and buttons are clearly labeled for screen readers, and verifying that interactive elements are large enough for users with limited dexterity. Labels, alt text for images, and voice-over features are tested to ensure that they provide a smooth and inclusive experience for users with disabilities. By adhering to Apple's accessibility features, the app ensures that it is usable by a broader range of users, including those with visual, auditory, and motor impairments.