# College ERP System

A comprehensive **Enterprise Resource Planning (ERP)** solution for college management built with modern technologies. This full-stack application demonstrates professional development practices and aligns with industry standards for Java and Web Development roles.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Skills & Technologies Demonstrated](#skills--technologies-demonstrated)
- [Job Role Alignment](#job-role-alignment)
- [API Documentation](#api-documentation)
- [Database Schema](#database-schema)
- [Testing](#testing)
- [Best Practices](#best-practices)
- [Installation & Setup](#installation--setup)
- [Development Workflow](#development-workflow)
- [Contributing](#contributing)

---

## 🎯 Project Overview

The College ERP System is a full-stack web application designed to manage:
- **Student Management** - Student registration, profile management, and academic tracking
- **Faculty/HOD Management** - Role-based dashboards for Heads of Departments and Professors
- **Course Management** - Course assignments and academic planning
- **Dashboard Analytics** - Real-time statistics and insights with interactive charts
- **Authentication & Authorization** - Role-based access control (Student, Professor, HOD)
- **Messaging System** - Inter-user communication platform

---

## 🛠️ Tech Stack

### **Frontend**
- **React.js** - Component-based UI development
- **Vite** - Fast build tool and development server
- **Tailwind CSS** - Responsive, utility-first styling
- **JavaScript (ES6+)** - Dynamic client-side functionality
- **HTML5/CSS3** - Semantic markup and advanced styling
- **Chart Libraries** - Data visualization and statistics

### **Backend**
- **Java** - Core backend logic and OOP principles
- **Spring Boot** - Microservices framework for REST APIs
- **Spring MVC** - Model-View-Controller architecture
- **Spring REST** - RESTful web service development
- **JDBC** - Database connectivity and operations
- **MySQL** - Relational database management

### **Database**
- **MySQL** - Production-grade relational database
- **CRUD Operations** - Create, Read, Update, Delete functionality

### **Version Control & DevOps**
- **GIT** - Repository management and version control

---

## ✨ Features

### **User Authentication & Role-Based Access**
- Multi-role login system (Student, Professor, HOD)
- Secure authentication and session management
- Role-based dashboard views

### **Student Portal**
- Dashboard with academic statistics
- Profile management
- Course enrollment and tracking
- Messaging with faculty
- Performance analytics with interactive charts

### **Faculty Dashboard**
- Course and student management
- Grade management and evaluation
- Performance tracking
- Communication with students

### **HOD Dashboard**
- Department-wide analytics
- Faculty oversight and management
- Academic planning and reporting
- Strategic insights

### **Responsive UI**
- Mobile-first design approach
- Seamless experience across all devices
- Consistent component library using Tailwind CSS

---

## 📁 Project Structure

```
College-ERP-Using-Reactjs-And-Java-Spring-Boot/
├── Back-End/
│   └── stud-erp/
│       ├── src/
│       │   ├── main/
│       │   │   ├── java/com/example/
│       │   │   │   ├── controller/          # Spring MVC Controllers
│       │   │   │   ├── service/             # Business logic
│       │   │   │   ├── repository/          # JDBC/Data access layer
│       │   │   │   ├── model/               # Entity classes
│       │   │   │   └── config/              # Spring configuration
│       │   │   └── resources/
│       │   │       └── application.properties  # DB & server config
│       │   └── test/
│       │       └── java/                    # JUnit & Mockito tests
│       └── pom.xml                          # Maven dependencies
│
├── Fron-End/
│   └── College-ERP/
│       ├── src/
│       │   ├── pages/                       # Page components
│       │   │   ├── auth/                    # Login & signup pages
│       │   │   └── dashboard/               # Role-based dashboards
│       │   ├── components/                  # Reusable React components
│       │   ├── layouts/                     # Layout components
│       │   ├── context/                     # React Context for state management
│       │   ├── API/                         # API client and store
│       │   ├── utils/                       # Utility functions
│       │   ├── data/                        # Mock and sample data
│       │   └── configs/                     # Configuration files
│       ├── package.json
│       ├── vite.config.js
│       └── tailwind.config.cjs
```

---

## 🏗️ Architecture

### **Three-Tier Architecture**
```
┌─────────────────────────────────────┐
│      Frontend Layer (React)          │
│  - UI Components & Pages             │
│  - State Management                  │
│  - Responsive Design                 │
└──────────────┬──────────────────────┘
               │ HTTP/REST API
┌──────────────▼──────────────────────┐
│      Application Layer (Spring Boot) │
│  - Controllers (Request handling)    │
│  - Services (Business logic)         │
│  - REST Endpoints                    │
└──────────────┬──────────────────────┘
               │ JDBC
┌──────────────▼──────────────────────┐
│     Data Layer (MySQL Database)      │
│  - Tables & Relationships            │
│  - CRUD Operations                   │
│  - Data Persistence                  │
└─────────────────────────────────────┘
```

### **Design Patterns Used**
- **MVC Pattern** - Separation of concerns
- **Repository Pattern** - Data access abstraction
- **Service Layer Pattern** - Business logic encapsulation
- **Component Pattern** - Reusable React components
- **Context Pattern** - State management in React

---

## 🚀 Getting Started

### **Prerequisites**
- Java JDK 11 or higher
- Maven 3.6+
- Node.js 16+ and npm
- MySQL 5.7+
- Git

### **Backend Setup**

1. Navigate to the backend directory:
```bash
cd Back-End/stud-erp
```

2. Configure MySQL database in `application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/college_erp
spring.datasource.username=root
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
```

3. Build the project:
```bash
mvn clean install
```

4. Run the Spring Boot application:
```bash
mvn spring-boot:run
```

Backend will be available at: `http://localhost:8080`

### **Frontend Setup**

1. Navigate to the frontend directory:
```bash
cd Fron-End/College-ERP
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

Frontend will be available at: `http://localhost:5173`

---

## 💼 Skills & Technologies Demonstrated

### **Java & Spring Boot**
- ✅ **Object-Oriented Programming (OOP)** - Classes, inheritance, polymorphism
- ✅ **Spring MVC** - Controllers, Views, Models
- ✅ **Spring Boot** - Auto-configuration, embedded server
- ✅ **Spring REST** - RESTful API design and implementation
- ✅ **Dependency Injection** - IoC container usage
- ✅ **Annotations** - @RestController, @Service, @Repository, etc.

### **Database & SQL**
- ✅ **MySQL** - Database design and management
- ✅ **JDBC** - Direct database connectivity
- ✅ **SQL** - Complex queries for CRUD operations
- ✅ **Entity Relationships** - Foreign keys, joins, constraints
- ✅ **Data Normalization** - Efficient database schema design

### **Frontend Development**
- ✅ **React.js** - Component-based UI architecture
- ✅ **HTML5** - Semantic markup and structure
- ✅ **CSS3** - Responsive styling and animations
- ✅ **JavaScript (ES6+)** - Modern JavaScript features
- ✅ **Tailwind CSS** - Utility-first responsive design
- ✅ **Responsive Design** - Mobile-first approach

### **Testing & Code Quality**
- ✅ **JUnit** - Unit testing framework
- ✅ **Mockito** - Mocking framework for testing
- ✅ **Test Cases** - Comprehensive test coverage
- ✅ **Code Quality** - Best practices and standards

### **Development Practices**
- ✅ **Git Version Control** - Repository management and collaboration
- ✅ **RESTful API Design** - Industry-standard API conventions
- ✅ **Code Organization** - Clean code architecture
- ✅ **Logging** - Logging configuration and debugging
- ✅ **Code Coverage** - Unit test coverage measurement

---

## 🎓 Job Role Alignment

This project directly aligns with the **IT Job Profile** requirements:

| Requirement | Implementation |
|---|---|
| **Responsive UI (HTML5, CSS3, JavaScript, Bootstrap)** | React with Tailwind CSS, responsive design across all pages |
| **Java Components & Modules** | Spring Boot controllers, services, and repositories |
| **MySQL Database & JDBC** | MySQL integration with JDBC for data persistence |
| **CRUD Operations** | Full CRUD implementation in service and controller layers |
| **Spring MVC** | MVC architecture for web application |
| **REST APIs (Spring REST/Boot)** | RESTful endpoints for all business operations |
| **OOP Principles** | Class hierarchies, inheritance, encapsulation throughout |
| **Unit Tests (JUnit & Mockito)** | Comprehensive test suite in `src/test/` |
| **Logging & Code Coverage** | Logging configuration and test coverage metrics |
| **GIT Repository** | Version control with meaningful commit history |
| **Microservices Basics** | Modular Spring Boot architecture with independent services |

---

## 📡 API Documentation

### **Authentication Endpoints**
```
POST   /api/auth/student/signup      - Student registration
POST   /api/auth/student/signin      - Student login
POST   /api/auth/professor/signup    - Professor registration
POST   /api/auth/hod/signin          - HOD login
POST   /api/auth/logout              - User logout
```

### **Student Endpoints**
```
GET    /api/students/{id}            - Get student profile
PUT    /api/students/{id}            - Update student profile
GET    /api/students/{id}/courses    - Get enrolled courses
GET    /api/students/{id}/grades     - Get academic records
POST   /api/students/{id}/messages   - Send message
GET    /api/students/{id}/dashboard  - Get dashboard data
```

### **Faculty Endpoints**
```
GET    /api/professors/courses       - Get assigned courses
POST   /api/professors/grades        - Post grades
GET    /api/professors/students      - Get student list
POST   /api/professors/messages      - Send message
```

### **HOD Endpoints**
```
GET    /api/hod/department           - Get department details
GET    /api/hod/faculty              - Get faculty list
GET    /api/hod/analytics            - Get department analytics
POST   /api/hod/reports              - Generate reports
```

---

## 🗄️ Database Schema

### **Key Tables**
- **users** - User accounts with roles and authentication
- **students** - Student profiles and enrollment data
- **professors** - Faculty information
- **courses** - Course catalog and details
- **enrollments** - Student course enrollments
- **grades** - Academic grades and evaluations
- **messages** - Inter-user communication
- **departments** - Department information

### **Entity Relationships**
- Users → Students (1:1)
- Users → Professors (1:1)
- Professors → Courses (1:N)
- Courses → Enrollments (1:N)
- Students → Enrollments (1:N)
- Users → Messages (1:N)

---

## 🧪 Testing

### **Backend Testing**
```bash
cd Back-End/stud-erp
mvn test                    # Run all tests
mvn test -Dtest=ClassName  # Run specific test class
mvn jacoco:report          # Generate code coverage report
```

### **Test Framework**
- **JUnit 5** - Unit testing
- **Mockito** - Mocking dependencies
- **Spring Test** - Spring Boot testing utilities

### **Sample Test Structure**
```java
@SpringBootTest
public class StudentServiceTest {
    @Mock
    private StudentRepository studentRepository;
    
    @InjectMocks
    private StudentService studentService;
    
    @Test
    public void testGetStudentById() {
        // Arrange, Act, Assert
    }
}
```

---

## ✅ Best Practices Implemented

### **Backend**
- ✅ Layered architecture (Controller → Service → Repository)
- ✅ Separation of concerns
- ✅ Exception handling and error responses
- ✅ Input validation and sanitization
- ✅ Logging at appropriate levels
- ✅ Meaningful variable and method naming
- ✅ JavaDoc comments for complex logic
- ✅ DRY (Don't Repeat Yourself) principle
- ✅ SOLID principles

### **Frontend**
- ✅ Component composition and reusability
- ✅ State management with React Context
- ✅ Consistent naming conventions
- ✅ Responsive design patterns
- ✅ Error boundaries and error handling
- ✅ CSS organization with Tailwind utility classes
- ✅ Protected routes and authentication checks
- ✅ API client abstraction layer

### **General**
- ✅ Git version control with meaningful commits
- ✅ .gitignore for sensitive and build files
- ✅ Environment configuration separation
- ✅ README documentation
- ✅ Code comments for clarity

---

## 🔧 Development Workflow

### **Git Workflow**
```bash
# Clone the repository
git clone <repository-url>

# Create a feature branch
git checkout -b feature/your-feature-name

# Make changes and commit
git add .
git commit -m "feat: add meaningful commit message"

# Push to remote
git push origin feature/your-feature-name

# Create pull request for code review
```

### **Code Review Checklist**
- [ ] Code follows project style guidelines
- [ ] Tests are written and passing
- [ ] No unnecessary dependencies added
- [ ] Documentation is updated
- [ ] Performance is optimized
- [ ] Security best practices followed

---

## 📦 Dependencies

### **Backend (Maven)**
```xml
<!-- Spring Boot -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- MySQL Driver -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
</dependency>

<!-- JUnit 5 -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
</dependency>

<!-- Mockito -->
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
</dependency>
```

### **Frontend (npm)**
```json
{
  "react": "^18.x",
  "vite": "^4.x",
  "tailwindcss": "^3.x"
}
```

---

## 📊 Performance Considerations

- **Database Indexing** - Indexed frequently queried columns
- **Query Optimization** - Efficient SQL queries and joins
- **Caching** - Backend caching for frequently accessed data
- **Lazy Loading** - Frontend component lazy loading where applicable
- **API Response Pagination** - Large data sets paginated for performance

---

## 🔒 Security Measures

- ✅ Password hashing and encoding
- ✅ Input validation and sanitization
- ✅ CORS configuration
- ✅ Role-based access control (RBAC)
- ✅ SQL injection prevention (parameterized queries)
- ✅ XSS protection in frontend
---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is open source and available under the MIT License.

---

## 👨‍💻 Author

College ERP System - A full-stack application demonstrating professional software development practices.

---

## 📞 Support & Contact

For questions or support, please open an issue in the repository or contact the project maintainers.

---

## 🎉 Conclusion

This **College ERP System** is an excellent portfolio project for **IT/Software Development roles** as it comprehensively demonstrates:

✅ Full-stack development capabilities  
✅ Modern technology stack proficiency  
✅ Best coding practices and design patterns  
✅ Database design and SQL expertise  
✅ RESTful API design  
✅ Responsive UI development  
✅ Testing and code quality focus  
✅ Professional development workflow  

The project directly aligns with industry requirements and is suitable for showcasing skills to potential employers in Java, Spring Boot, and Full-Stack development roles.
