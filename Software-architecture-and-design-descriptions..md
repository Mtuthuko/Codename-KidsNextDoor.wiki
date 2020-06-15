 ### Brief:
Here, we are going to have mainly diagrams and short descriptions of what they are and how they help us realise the architecture and design of the Exam Schedule Interactive User Interface.

##  Development View:

### 1. Component Diagram 
The diagram below describes the different components that interact with the system. Web browser interacts with the exam schedule through an interface.  The web browser does not directly interact with the database. 
![Componet Diagram](https://www.lucidchart.com/publicSegments/view/b463c86b-140e-4728-9dbd-c7cb88c0b3c3/image.jpeg)

##  Logical View:

### 2. State Diagram(s)
The state diagram below shows different states as the clashes are being resolved.
![State Diagram](https://app.lucidchart.com/publicSegments/view/d2ae7f41-3f23-493f-9415-5c6e1b261ccf/image.jpeg)

### 3. Class Diagram
The Class Diagram below shows the relationship between classes and attributes.
![Class diagram](https://imagizer.imageshack.com/img924/8628/aUKbZJ.jpg)

##  Physical View:
### 4. Deployment Diagram 
The deployment diagram shows the distribution of the system in 3 different devices.
![Deployment Diagram](https://www.lucidchart.com/publicSegments/view/45ca8275-9413-410e-8431-353349a5d8e5/image.jpeg)

The MVC architecture pattern was used in deploying the system. We found that using this pattern we could insure separation of concerns and add to our application’s adaptability.

Our Models and Controllers sit on our server-side of the application and the Views are generated from the server to the Presentation Layer(Client) of the application. 
![The visuals of the architecture application used](https://miro.medium.com/max/1400/0*Qf1s2lG86MjX-Zcv.jpg)


##  Process View:
### 5. Activity Diagram(s)
The activity diagram below shows how an exam is booked and scheduled. 
![Book and Create an Exam AD](https://app.lucidchart.com/publicSegments/view/e17d5ab9-d004-41c5-ac60-5d7d2323266c/image.jpeg)
The activity diagram below shows how EGOs, School Admins, and students view the timetable.
![View Timetable AD](https://app.lucidchart.com/publicSegments/view/3788db47-91bf-4916-ae87-cd728070eb72/image.jpeg)

This activity diagram that is shown below, shows how EGOs and School Admins view the exam booking.
![View Bookings AD](https://app.lucidchart.com/publicSegments/view/0f647958-5614-4866-a28d-eac23e70cd37/image.jpeg)


### 6. Sequence Diagram(s)
This sequence diagram a sequence of events on how an exam is scheduled.
![Schedule Exam SD](https://www.lucidchart.com/publicSegments/view/d3612ed5-e518-4d09-b64e-cfe6e64c8309/image.jpeg)

The sequence diagram below shows how an exam is booked by school admins.
![Book Exam SD](https://app.lucidchart.com/publicSegments/view/bb63d5b1-969c-48b3-82ef-3bcf884b94dd/image.jpeg)

##  Scenarios:
### 7. Use Case Diagram
The use case diagram below shows the system features identified. 
![USe Case Diagram](https://app.lucidchart.com/publicSegments/view/b7956fe3-f7df-451a-b869-fb5f586cca49/image.jpeg)

