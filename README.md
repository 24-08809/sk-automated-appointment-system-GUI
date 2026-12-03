# 💻 SK Automated Appointment and Management System

## 📌 Project Description

The **SK Automated Appointment and Management System** is a Java-based desktop application designed to help residents manage their appointments with the Sangguniang Kabataan (SK). The system provides a graphical user interface where residents can submit appointment requests, view their appointments, and check available services and announcements.

It also provides features for SK Officials and Staff to view and manage appointment records. SK Officials can update appointment statuses, manage services, and publish announcements, while Staff can access appointment and resident records.

The program is developed using Java and applies the four main Object-Oriented Programming (OOP) principles: Encapsulation, Inheritance, Abstraction, and Polymorphism.

## 🎯 Problem Being Addressed

The **SK Automated Appointment System** aims to address the difficulties encountered by the Sangguniang Kabataan (SK) in managing appointments, youth records, and community announcements. The traditional manual process of scheduling appointments can lead to delays, scheduling conflicts, and inconvenience for residents who need to visit the SK office. Additionally, collecting and organizing Katipunan ng Kabataan (KK) profiling information manually can be time-consuming and may result in incomplete or disorganized records. Important announcements about SK programs, activities, events, and other community updates may also fail to reach the youth on time. Through this system, these problems can be minimized by providing an organized digital platform for appointment scheduling, KK profiling, and sharing important announcements.

## 📋 Project Objectives

The main objective of the **SK Automated Appointment System** is to develop a digital platform that improves the management of appointments, youth profiling, and announcements of the Sangguniang Kabataan (SK) office.

Specifically, the project aims to:

1. Automate Appointment Scheduling – Allow residents and youth to request appointments online by selecting their preferred date, time, and purpose of visit.

2. Provide an Announcement Platform – Allow SK officials to post important announcements, upcoming events, programs, activities, and other community updates.

3. Organize Youth Records – Maintain accurate, accessible, and well-organized youth information for easier monitoring and planning of SK programs.

4. Improve Communication – Make it easier for SK officials to share information and updates with the youth and other residents.

5. Increase Efficiency and Accessibility – Reduce manual paperwork, scheduling conflicts, and waiting time while making SK services more convenient and accessible.

6. Support Better Decision-Making – Help SK officials use organized youth data to identify the needs and interests of the youth and develop appropriate programs and activities.

## 🧑‍🤝‍🧑Target Users

The SK Automated Appointment and Management System is designed for the following users:

| Target Users | Description |
|---|---|
| **Residents** | Can submit appointment requests, view appointments, and check available services and announcements. |
| **SK Officials** | Can manage appointment requests, update appointment statuses, manage services, and publish announcements. |
| **SK Staff** | Can access and manage appointment records and resident information. |

## 🚀 Main Features

| Feature | Description |
|---|---|
| 👤 **Role Selection and User Information** | Allows users to enter their name and email address and select their role as Resident, SK Official, or Staff. |
| 📅 **Appointment Booking** | Allows residents to submit appointment requests. |
| 🗂️ **Appointment Management** | Allows SK officials to view and update appointment statuses. |
| 🛠️ **Service Management** | Allows SK officials to add available SK services. |
| 📢 **Announcement Management** | Allows SK officials to publish announcements. |
| 🧑‍🤝‍🧑 **Resident Information** | Allows SK officials and staff to view resident information. |
| 📋 **Services and Announcements Display** | Allows residents to view available services and published announcements. |

## 💻 Technologies Used

| Technology | Purpose |
|---|---|
| ☕ **Java** | Main programming language used to develop the application. |
| 🖥️ **Java Swing** | Used to create the graphical user interface, including windows, buttons, forms, tables, and panels. |
| 🎨 **Java AWT** | Used for graphical components, layouts, colors, and interface styling. |
| 📅 **Java Time API** | Used for handling and validating appointment dates through LocalDate. |
| 📚 **Java Collections Framework** | Uses ArrayList and List to manage appointments, services, and announcements. |
| ⚙️ **JDK 17 or later** | Required to compile and run the application. |
| 💻 **Visual Studio Code** | Used as the development environment. |
| 🐙 **GitHub** | Intended platform for storing and sharing the project's source code and documentation. |


## Object-Oriented Programming Concepts Applied

The following sections explain how the four OOP principles are implemented throughout the program.

### 💻 Encapsulation

Encapsulation is applied by declaring class attributes as private and providing public getter and setter methods to control access to the data.

**User.java**
```java
private final String id;
private String name;
private String email;

public String getId() {
    return id;
}

public String getName() {
    return name;
}

public String getEmail() {
    return email;
}

public void setName(String name) {
    this.name = name;
}

public void setEmail(String email) {
    this.email = email;
}
```

In User.java, the attributes id, name, and email are declared as private. They cannot be accessed directly outside the class. Getter methods allow other classes to retrieve their values, while setter methods allow controlled updates to the name and email.

**Appointment.java**
```java
private final int id;
private final String residentName;
private final String email;
private final String service;
private final LocalDate date;
private final String purpose;
private String status;

public String getStatus() {
    return status;
}

public void setStatus(String status) {
    this.status = status;
}
```

In Appointment.java, the appointment information is protected using private attributes. The getter methods provide access to appointment details, while setStatus() allows the appointment status to be updated when an SK Official changes a request.

This demonstrates how encapsulation protects important system information and provides controlled access to the data.

### Inheritance

Inheritance allows a class to acquire the attributes and methods of another class. In this system, Resident, SKOfficial, and SKStaff inherit from the abstract User class.

**Resident.java**
```java
public class Resident extends User {
    private String address;
    private String contactNumber;

    public Resident(String id, String name, String email,
                    String address, String contactNumber) {
        super(id, name, email);
        this.address = address;
        this.contactNumber = contactNumber;
    }
}
```

The Resident class extends User, allowing it to inherit the common user information such as ID, name, and email. It also contains additional attributes specific to residents, such as address and contact number.

**SKOfficial.java**
```java
public class SKOfficial extends User {
    private String position;

    public SKOfficial(String id, String name,
                      String email, String position) {
        super(id, name, email);
        this.position = position;
    }
}
```

The SKOfficial class also extends User. It inherits the common user attributes and adds a position attribute that identifies the official's role.

**SKStaff.java**
```java
public class SKStaff extends User {
    public SKStaff(String id, String name, String email) {
        super(id, name, email);
    }
}
```

The SKStaff class inherits the common information and methods from User without needing to rewrite the same attributes and methods.

Through inheritance, the system avoids unnecessary code repetition and organizes different user types under one parent class.

### Abstraction

Abstraction is implemented through the abstract User class. It provides common information and defines a method that must be implemented by its subclasses.

**User.java**
```java
public abstract class User {
    private final String id;
    private String name;
    private String email;

    public User(String id, String name, String email) {
        this.id = id;
        this.name = name;
        this.email = email;
    }

    public abstract String getRole();
}
```

The User class is declared abstract, which means it cannot be instantiated directly. Instead, it serves as a general parent class for Resident, SKOfficial, and SKStaff.

The abstract getRole() method defines a common behavior that every subclass must provide. The User class establishes what information and behavior user types share without specifying the exact role returned by each subclass.

This makes the program more organized and allows different user types to follow the same structure.

### 💻 Polymorphism

Polymorphism allows different classes to provide their own implementation of the same method. In this system, the subclasses override the getRole() method inherited from User.

**Resident.java**
```java
@Override
public String getRole() {
    return "Resident";
}
```

**SKOfficial.java**
```java
@Override
public String getRole() {
    return "SK Official";
}
```

**SKStaff.java**
```java
@Override
public String getRole() {
    return "Staff";
}
```

Each subclass provides its own implementation of getRole(), depending on the type of user.

The polymorphism is demonstrated in Main.java:

```java
JLabel welcome = new JLabel(
    " " + currentUser.getName()
    + "  |  " + currentUser.getRole() + " "
);
```

Although currentUser is declared using the User type, the program calls the overridden getRole() method of the actual object assigned to it. This allows the system to display the correct user role without requiring separate code for every user type.

Therefore, polymorphism helps the system handle different user roles through a common parent class and method.

## Program Structure

### Main Class (Main.java)

**ROLE:** Main controller and graphical user interface of the system.

**RESPONSIBILITIES:**
- Displays the welcome and login screen.
- Allows users to select their role.
- Displays the appropriate dashboard based on the selected role.
- Handles appointment booking and viewing.
- Provides appointment management for SK Officials and Staff.
- Handles service and announcement management.
- Displays resident records.

**RELATIONSHIPS:**
- Uses User, Resident, SKOfficial, and SKStaff.
- Creates and manages Appointment objects.
- Uses ArrayList through List collections to store appointments, services, and announcements.

### User Class (User.java)

**ROLE:** Abstract parent class for all system users.

**DATA:**
- ID
- Name
- Email

**RESPONSIBILITIES:**
- Stores common user information.
- Provides getter and setter methods.
- Declares the abstract getRole() method.

**RELATIONSHIP:**
- Parent class of Resident, SKOfficial, and SKStaff.

### Resident Class (Resident.java)

**ROLE:** Represents residents who use the system to request appointments.

**DATA:**
- Address
- Contact Number

**RESPONSIBILITIES:**
- Inherits common user information.
- Provides resident-specific information.
- Returns the Resident role.

**RELATIONSHIP:**
- Extends User.

### SKOfficial Class (SKOfficial.java)

**ROLE:** Represents SK Officials who manage system records and services.

**DATA:**
- Position

**RESPONSIBILITIES:**
- Inherits common user information.
- Provides the official's position.
- Returns the SK Official role.

**RELATIONSHIP:**
- Extends User.

### SKStaff Class (SKStaff.java)

**ROLE:** Represents staff members who access appointment and resident records.

**RESPONSIBILITIES:**
- Inherits common user information.
- Returns the Staff role.

**RELATIONSHIP:**
- Extends User.

### Appointment Class (Appointment.java)

**ROLE:** Represents an appointment submitted by a resident.

**DATA:**
- Appointment ID
- Resident Name
- Email
- Service
- Appointment Date
- Purpose
- Status

**RESPONSIBILITIES:**
- Stores appointment information.
- Provides getter methods for appointment details.
- Allows the appointment status to be updated.

**RELATIONSHIP:**
- Used by Main.java to create, display, and manage appointment records.

## How to Run the Program

### PREREQUISITES

1. Make sure Java Development Kit (JDK) is installed on your computer.
2. Open a terminal and check the Java installation:

```bash
java -version
javac -version
```

3. Make sure Visual Studio Code is installed.

### RUNNING THE PROGRAM

1. Download and extract the project ZIP file.
2. Open Visual Studio Code.
3. Select **File**, then **Open Folder**.
4. Select the SK-Automated-Appointment-Java-GUI project folder.
5. Open the integrated terminal.
6. Navigate to the source folder:

```powershell
cd src
```

7. Compile all Java source files:

```powershell
javac *.java
```

8. After successful compilation, run the application:

```powershell
java Main
```

9. The SK Automated Appointment System graphical interface should appear.

## How to Navigate the Program

### 1. Welcome/Login Screen
- Enter your full name and email address.
- Select your user role: Resident, SK Official, or Staff.
- Enter the additional information requested by the screen.
- Click Continue to Dashboard.

### 2. Resident Dashboard
- Book Appointment – Submit an appointment request.
- My Appointments – View submitted appointment records.
- Services & Announcements – View available services and announcements.

### 3. Appointment Booking
- Enter the resident's name and email.
- Select an available service.
- Enter the appointment date using YYYY-MM-DD format.
- Provide the purpose of the appointment.
- Click Submit Appointment.

### 4. SK Official Dashboard
- Appointments – View appointment requests and update their statuses.
- Manage Services – Add available SK services.
- Announcements – Publish announcements.
- Residents – View resident records associated with appointments.

### 5. Staff Dashboard
- Appointments – View appointment records.
- Residents – View resident records.

### 6. Appointment Status Management
SK Officials can select an appointment and update its status to:
- Pending
- Approved
- Rejected

## Sample Output

Insert screenshots of the actual running application in this section.

**1. Welcome/Login Screen**

Shows the system title, user information fields, role selection, and Continue to Dashboard button.
<img width="1917" height="1077" alt="Login" src="https://github.com/user-attachments/assets/8913165f-56a2-40c0-8317-33f4ff104607" />



**2. Resident Dashboard**

Shows the available tabs for booking appointments, viewing appointments, and checking services and announcements.
<img width="1903" height="1077" alt="Resident" src="https://github.com/user-attachments/assets/5ace12c0-b920-4e7b-b3e8-ffc0a770a15f" />


**3. Appointment Booking Screen**

Shows the form used by residents to submit an appointment request.
<img width="1918" height="1078" alt="Appointment" src="https://github.com/user-attachments/assets/04d19069-d84e-4379-a64b-167f86166fc8" />


**4. My Appointments Screen**

Shows the resident's submitted appointment records.
<img width="1917" height="1077" alt="my appointment" src="https://github.com/user-attachments/assets/88c8ec32-dc59-4bf3-8087-c6079844d792" />


**5. SK Official Dashboard**

Shows the appointment management, service management, announcements, and residents tabs.
<img width="1888" height="1073" alt="SK OFFI" src="https://github.com/user-attachments/assets/181d5ff5-df90-4039-b5f0-66a3bcc70027" />


**6. Service Management Screen**

Shows the available services and the Add Service function.
<img width="1901" height="1078" alt="Service Management" src="https://github.com/user-attachments/assets/a9a5b49c-627c-4dbd-8dbf-632976c90cc7" />


**7. Announcement Management Screen**

Shows the announcements and the Publish Announcement function.
<img width="1915" height="1078" alt="Announcement Management" src="https://github.com/user-attachments/assets/b059abf3-3dff-4add-a6d4-778621383d84" />


**8. Staff Dashboard**

Shows the appointment and resident record tabs available to staff.
<img width="1910" height="1078" alt="STAFF" src="https://github.com/user-attachments/assets/98c66332-a406-40bf-8e5d-9ce88489ab6f" />


## Author and Acknowledgement

### SK Automated Appointment and Management System

### Project Information

This program was developed as a project requirement for the Object-Oriented Programming course.

| **Category** | **Details** |
|---|---|
| **Project Title** | SK Automated Appointment and Management System |
| **Institution** | Batangas State University |
| **Course** | Object-Oriented Programming |
| **Lead Programmer** | Desepeda, Andrey |
| **Team Member 1** | Medrano, Angelica |
| **Team Member 2** | Panganiban, Jamilla B. |

### Acknowledgment

Special thanks to our instructor for providing guidance and knowledge about Object-Oriented Programming concepts throughout the development of this project.


## Future Enhancements

Future improvements may include database integration to permanently store appointment records, secure login and authentication for different user roles, appointment notifications, and additional features for managing resident information and SK services.

The system may also be improved by adding more functions to the Staff dashboard and enhancing the graphical interface to provide a better user experience.
