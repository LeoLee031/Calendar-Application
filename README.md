# 📅 Calendar Application - Task Management System

**A comprehensive desktop application for task management with multi-view layouts, user authentication, and role-based functionality**

[![Java](https://img.shields.io/badge/Java-11+-ED8B00?logo=java)](https://www.oracle.com/java/)
[![JavaFX](https://img.shields.io/badge/JavaFX-17+-4B9CD3?logo=java)](https://openjfx.io/)
[![SceneBuilder](https://img.shields.io/badge/SceneBuilder-FXML-9B59B6)](https://gluonhq.com/products/scene-builder/)
[![JSON](https://img.shields.io/badge/Gson-2.8.9-000000?logo=json)](https://github.com/google/gson)

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/chs415009/Calendar-Application.git
cd Calendar-Application

# Ensure Gson library is in classpath
# Build and run in your Java IDE
```

**Demo Accounts:**
- Normal User: Create any standard account
- VIP User: Register with VIP privileges for advanced features

---

## 📸 Application Screenshots

### 🔐 User Authentication System
<div style="display: flex; gap: 20px;">
  <img src="./images/login.png" alt="Login Interface" width="400" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
  <img src="./images/register.png" alt="Registration System" width="400" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</div>

*Secure login system with user registration and role assignment*

### 📊 Multi-View Task Management Interface

#### **Inbox & Today Views**
<div style="display: flex; gap: 20px;">
  <img src="./images/inbox.png" alt="Inbox View" width="400" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
  <img src="./images/today.png" alt="Today View" width="400" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</div>

*Comprehensive task overview and daily focus view*

#### **Weekly & Monthly Calendar Integration**
<div style="display: flex; gap: 20px;">
  <img src="./images/weekly.png" alt="Weekly View" width="400" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
  <img src="./images/monthly.png" alt="Monthly View" width="400" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</div>

*Interactive calendar navigation with temporal task organization*

### ⚙️ Task Management Operations
<div style="display: flex; gap: 15px;">
  <img src="./images/add.png" alt="Task Creation" width="250" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
  <img src="./images/edit.png" alt="Task Editing" width="250" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
  <img src="./images/filter.png" alt="Task Filtering" width="250" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</div>

*Full CRUD operations with advanced filtering and validation*

### 👑 VIP User Advanced Features
<div style="display: flex; gap: 20px;">
  <img src="./images/VIP add.png" alt="VIP Task Creation" width="400" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
  <img src="./images/VIP delete.png" alt="VIP Batch Operations" width="400" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
</div>

*Premium functionality: Recurring tasks and batch operations*

---

## 💼 Technical Showcase

### 🏗️ **Enterprise-Grade Architecture**
- **Desktop Application**: JavaFX-based GUI with responsive design
- **MVC Pattern**: Clean separation of Model, View, and Controller layers
- **Data Persistence**: JSON serialization using Google Gson library
- **Authentication System**: Role-based access control with inheritance hierarchy
- **Event-Driven Architecture**: JavaFX event handling with observer patterns
- **Cross-Platform Compatibility**: Java 11+ compatibility across operating systems

### ⚙️ **Advanced Software Engineering Practices**

#### **Object-Oriented Design Patterns:**
- **Inheritance Hierarchy**: User class polymorphism (Normal/VIP users)
- **MVC Architecture**: Separation of concerns across application layers
- **Observer Pattern**: Event-driven UI updates and state management
- **Factory Pattern**: Consistent object creation and initialization
- **Singleton Pattern**: Centralized data management and session handling
- **Strategy Pattern**: Different view implementations for the same data

#### **Desktop Application Development:**
- **FXML-Based UI**: Declarative interface design with SceneBuilder integration
- **Scene Navigation**: Multi-window management and view transitions
- **Data Binding**: Automatic UI updates with model changes
- **Input Validation**: Form validation with user feedback systems
- **Resource Management**: Proper memory management and file I/O operations

---

## 🛠️ **Technical Implementation**

### **Application Architecture**

#### Data Models & Business Logic
```java
// User hierarchy with role-based functionality
public abstract class User {
    protected String username;
    protected String password;
    protected UserType userType;
    
    public abstract boolean canPerformAdvancedOperations();
}

public class VIPUser extends User {
    @Override
    public boolean canPerformAdvancedOperations() {
        return true; // Recurring tasks, batch operations
    }
}

// Task model with comprehensive data structure
public class Task {
    private String taskId;
    private String description;
    private LocalDateTime dateTime;
    private Set<String> tags;
    private RecurrencePattern recurrence; // VIP feature
    private TaskStatus status;
}
```

#### JSON Data Persistence
```java
// Gson-based serialization with type adapters
public class DataManager {
    private final Gson gson;
    private final String dataFilePath;
    
    public void saveUserData(User user) {
        // Custom serialization with error handling
        try (FileWriter writer = new FileWriter(dataFilePath)) {
            gson.toJson(user, writer);
        } catch (IOException e) {
            handleDataPersistenceError(e);
        }
    }
    
    public User loadUserData() {
        // Deserialization with validation
    }
}
```

### **JavaFX Controller Architecture**
```java
// FXML Controller with dependency injection
public class MainViewController implements Initializable {
    @FXML private ListView<Task> taskListView;
    @FXML private DatePicker taskDatePicker;
    @FXML private TextField taskDescriptionField;
    
    private TaskService taskService;
    private UserService userService;
    
    @Override
    public void initialize(URL location, ResourceBundle resources) {
        setupEventHandlers();
        initializeDataBindings();
        configureValidation();
    }
    
    @FXML
    private void handleTaskCreation(ActionEvent event) {
        // Input validation and task creation logic
        if (validateTaskInput()) {
            Task newTask = taskService.createTask(getTaskData());
            updateTaskList(newTask);
        }
    }
}
```

---

## ✨ **Key Features & Functionality**

### 📚 **Core Task Management System**
- **Multi-View Interface**: Four distinct viewing modes (Inbox, Today, Weekly, Monthly)
- **Task CRUD Operations**: Complete create, read, update, delete functionality
- **Date-Based Organization**: Calendar integration with temporal task sorting
- **Tag-Based Filtering**: Advanced search and categorization system
- **Real-Time Updates**: Immediate UI reflection of data changes

### 🔐 **Security & User Management**
- **Role-Based Authentication**: Secure login with user type differentiation
- **Session Management**: Persistent login state across application sessions
- **Data Validation**: Input sanitization and business rule enforcement
- **Permission System**: Feature access control based on user privileges

### 👑 **Advanced VIP Features**
- **Recurring Tasks**: Complex recurrence patterns (daily, weekly, monthly)
- **Batch Operations**: Mass task deletion with confirmation dialogs
- **Enhanced UI**: Additional interface elements for premium functionality
- **Data Analytics**: Extended task statistics and reporting capabilities

### 🎨 **User Experience Design**
- **Intuitive Navigation**: Calendar-style interface with familiar interactions
- **Responsive Layout**: Adaptive UI components for different screen sizes
- **Visual Feedback**: Loading states, success/error messages, confirmations
- **Keyboard Shortcuts**: Power user features for efficient task management

---

## 🏗️ **Software Engineering Highlights**

### **Clean Code Practices**
- **SOLID Principles**: Adherence to object-oriented design principles
- **Design Patterns**: Strategic implementation of proven architectural patterns
- **Code Organization**: Logical package structure with clear dependencies
- **Documentation**: Comprehensive javadoc and inline comments

### **Quality Assurance**
- **Input Validation**: Comprehensive form validation with user feedback
- **Error Handling**: Graceful error recovery with user-friendly messaging
- **Data Integrity**: Validation rules and referential integrity maintenance
- **Testing Strategy**: Unit testing approach for critical business logic

### **Performance Optimization**
- **Lazy Loading**: Efficient data loading strategies for large datasets
- **Memory Management**: Proper object lifecycle and garbage collection
- **Event Handling**: Optimized event listeners and UI responsiveness
- **Data Structures**: Efficient collections usage for task management

---

## 💻 **Technology Stack**

### **Core Technologies**
- **Java 11+**: Modern Java features including lambda expressions and streams
- **JavaFX 17+**: Rich desktop application framework with FXML support
- **Scene Builder**: Visual FXML editor for rapid UI development
- **Google Gson 2.8.9**: JSON serialization/deserialization library

### **Development Tools & Practices**
- **IDE Integration**: Full support for IntelliJ IDEA, Eclipse, NetBeans
- **Maven/Gradle**: Build automation and dependency management
- **Git Version Control**: Professional version control with branching strategies
- **Code Quality Tools**: Static analysis and formatting standards

### **Design & Architecture**
- **FXML**: Declarative UI markup with CSS styling support
- **CSS3**: Modern styling with responsive design principles
- **MVC Pattern**: Industry-standard architectural pattern implementation
- **Observer Pattern**: Event-driven programming for UI updates

---

## 🎯 **Development Methodology**

### **Requirements Analysis**
- **User Story Mapping**: Feature prioritization based on user value
- **Technical Specification**: Detailed architecture planning and documentation
- **Database Design**: Entity relationship modeling and data flow analysis
- **UI/UX Planning**: Wireframing and user experience optimization

### **Implementation Strategy**
- **Agile Development**: Iterative development with incremental feature delivery
- **Test-Driven Development**: Unit tests for critical business logic validation
- **Code Review Process**: Peer review and quality assurance practices
- **Documentation-First**: Comprehensive README and API documentation

---

## 📱 **System Requirements & Setup**

### **Prerequisites**
- **Java Development Kit (JDK) 11 or higher**
- **JavaFX SDK** (if not included in JDK)
- **IDE Support**: IntelliJ IDEA, Eclipse, or NetBeans

### **Installation & Configuration**
```bash
# Clone the repository
git clone https://github.com/chs415009/Calendar-Application.git
cd Calendar-Application

# Verify Gson library configuration
# Located in: ./libs/gson-2.8.9.jar
# Ensure library is added to project classpath

# Build and run through IDE
# OR compile manually:
javac -cp "libs/*:src" src/**/*.java
java -cp "libs/*:src" com.calendar.Main
```

### **Library Dependencies**
<img src="./images/Libraries.png" alt="Library Configuration" width="600" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">

*Proper Gson library integration in project classpath*

---

## 🎯 **Learning Outcomes & Skills Demonstrated**

### **Object-Oriented Programming Mastery**
- **Inheritance & Polymorphism**: User hierarchy with role-based functionality
- **Encapsulation**: Private data members with controlled access methods
- **Abstraction**: Interface design and implementation for extensibility
- **Composition**: Complex object relationships and dependency management

### **Desktop Application Development**
- **JavaFX Framework**: Modern GUI development with FXML integration
- **Event-Driven Programming**: User interaction handling and state management
- **Scene Navigation**: Multi-window applications with view transitions
- **Data Binding**: Automatic UI synchronization with model changes

### **Software Architecture & Design**
- **MVC Pattern**: Clean separation of concerns across application layers
- **Design Patterns**: Strategic implementation of architectural patterns
- **Data Persistence**: File I/O operations with JSON serialization
- **Error Handling**: Comprehensive exception management and user feedback

### **Professional Development Practices**
- **Version Control**: Git workflow with feature branches and commits
- **Code Documentation**: Javadoc and inline documentation standards
- **Project Structure**: Logical organization of packages and resources
- **Build Management**: Dependency configuration and classpath management

---

## 🌟 **Project Highlights**

### **Technical Complexity**
- **Multi-Entity Data Models**: Users, Tasks, Tags, Sessions, Recurrence Patterns
- **Role-Based Authorization**: Hierarchical user permissions with inheritance
- **Calendar Integration**: Date/time manipulation with temporal organization
- **Data Serialization**: Complex object graph persistence with Gson

### **Engineering Excellence**
- **SOLID Principles**: Adherence to professional software development standards
- **Design Pattern Implementation**: Strategic use of proven architectural solutions
- **User Experience Focus**: Intuitive interface design with comprehensive functionality
- **Code Maintainability**: Well-structured, documented, and extensible codebase

### **Business Logic Implementation**
- **Task Lifecycle Management**: Complete CRUD operations with validation
- **Advanced Filtering**: Multi-criteria task search and organization
- **Recurring Task Logic**: Complex recurrence pattern implementation
- **Data Integrity**: Referential integrity and business rule enforcement

---

## 📚 **Academic & Professional Context**

This project was developed as part of an **Object-Oriented Design** course, demonstrating:

### **Academic Excellence**
- **OOP Principles**: Comprehensive application of inheritance, polymorphism, encapsulation
- **GUI Development**: Professional-grade desktop application with JavaFX
- **Software Engineering**: Industry-standard practices and architectural patterns
- **Problem-Solving**: Complex requirements analysis and technical implementation

### **Industry Readiness**
- **Professional Standards**: Enterprise-quality code organization and documentation
- **Scalable Architecture**: Design patterns that support future feature development
- **User-Centric Design**: Focus on usability and user experience optimization
- **Technical Communication**: Clear documentation suitable for team collaboration

---

## 📞 **Contact Information**

**Yuan Chang Lee**  
📧 Email: [leoleeleo2000@gmail.com]  
💼 LinkedIn: [linkedin.com/in/yuan-chang-lee]  
🌐 GitHub: [github.com/LeoLee031]  

---

*This project demonstrates advanced Java programming capabilities, object-oriented design expertise, and desktop application development skills suitable for enterprise software development roles. The implementation showcases both technical proficiency and software engineering best practices essential in professional development environments.*