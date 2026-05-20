# UNI APP - University Management Desktop Application

UNI APP is a JavaFX desktop application for managing university users, courses, role-based access, profile data, and simple group chat interactions. The codebase is organized as a Maven Java project and connects to a MySQL database through JDBC.

The application is built around three user roles visible in the code: `student`, `profesor`, and `administrator`. Each role is routed to a different JavaFX interface after login, with controllers handling registration, search, course operations, user administration, profile display, and chat persistence.

## Problem Solved

University administration often involves several related workflows: registering users, separating access by role, maintaining course records, viewing personal academic data, and supporting communication between users. This project addresses those workflows in a single desktop application backed by a relational database.

The current implementation focuses on the foundations of an academic management tool:

- Authenticate users from a `Users` table.
- Register students, professors, and administrators.
- Route users to role-specific interfaces.
- Manage users and courses through JavaFX views.
- Search users by name or role.
- Persist and load group chat messages from MySQL.
- Display stored personal information for the logged-in user.

## Main Features

- **Role-based login flow**: `ControllerLogin` validates credentials against MySQL and opens the student, professor, or administrator interface based on the stored `role`.
- **User registration**: `ControllerRegister` collects account and personal data including username, password, email, CNP, name, phone, address, IBAN, contract number, and role.
- **Administrator user management**: `ControllerAdmin` supports loading users into a `TableView`, adding users, editing user details, changing roles, deleting users, and filtering users by username or role.
- **Course management**: Course data is loaded from the `Courses` table, shown in list/table views, and can be added, updated, or removed from the database.
- **Professor interface**: `ProfInterface` provides user search, course management actions, personal data display, a grade table placeholder, and group chat.
- **Student interface**: `ControllerUI` provides user search, course listing, personal data display, logout, and group chat.
- **Search and filtering**: JavaFX `FilteredList`, `SortedList`, and observable collections are used to filter visible user data.
- **Group chat persistence**: `GroupChatMessage`, `ChatMessage`, `ChatDAO`, `ControllerUI`, and `ProfInterface` store and load chat messages from database tables.
- **Domain model classes**: Separate Java classes model users, students, professors, administrators, courses, grades, and chat messages.

## Tech Stack

- **Language**: Java 21
- **UI framework**: JavaFX Controls and JavaFX FXML
- **Build tool**: Maven with Maven Wrapper (`mvnw`, `mvnw.cmd`)
- **Database access**: JDBC through `java.sql`
- **Database expected by code**: MySQL at `localhost:3306/proiect1`
- **Testing dependency present**: JUnit 5 dependencies are declared in `pom.xml`, although no test classes are currently committed.
- **IDE metadata**: IntelliJ IDEA project files are present under `.idea/`.

## Architecture / Folder Structure

```text
proiect-bd/
|-- pom.xml
|-- mvnw
|-- mvnw.cmd
|-- src/
|   `-- main/
|       |-- java/
|       |   |-- module-info.java
|       |   `-- sample/
|       |       |-- Main.java
|       |       |-- DatabaseConnection.java
|       |       |-- ControllerLogin.java
|       |       |-- ControllerRegister.java
|       |       |-- ControllerUI.java
|       |       |-- ProfInterface.java
|       |       |-- ControllerAdmin.java
|       |       |-- AddUserDialogController.java
|       |       |-- EditUserDialogController.java
|       |       |-- ViewCourseDialogController.java
|       |       |-- ChatDAO.java
|       |       |-- ChatMessage.java
|       |       |-- GroupChatMessage.java
|       |       |-- User.java
|       |       |-- Student.java
|       |       |-- Professor.java
|       |       |-- Administrator.java
|       |       |-- Course.java
|       |       |-- StudentGrade.java
|       |       |-- SearchModel.java
|       |       |-- login.fxml
|       |       |-- register.fxml
|       |       `-- userinterface.fxml
|       `-- resources/
|           `-- sample/
|               `-- hello-view.fxml
`-- .gitignore
```

### Component Responsibilities

- `Main.java` starts the JavaFX application and loads `login.fxml`.
- `DatabaseConnection.java` centralizes JDBC connection creation.
- `ControllerLogin.java` handles login validation and role-based scene switching.
- `ControllerRegister.java` handles account creation and registration form validation.
- `ControllerUI.java` implements the student-facing interface.
- `ProfInterface.java` implements the professor-facing interface.
- `ControllerAdmin.java` implements administrator workflows for users and courses.
- `*DialogController.java` classes support modal-style user and course operations.
- Model classes such as `User`, `Course`, `Professor`, and `GroupChatMessage` represent records loaded from the database.
- FXML files define JavaFX layouts for login, registration, and the student interface.

## Database Model Inferred from the Code

No SQL migration or schema file is currently committed. Based on the SQL statements in the controllers, the application expects tables with at least these columns:

```sql
Users(
  user_id,
  username,
  password,
  role,
  cnp,
  nume,
  prenume,
  adresa,
  nr_telefon,
  email,
  iban,
  nr_contract
)

Courses(
  course_id,
  course_name,
  professor_name,
  professor_id
)

Profesori(
  professor_id,
  professor_name,
  user_id,
  min_hours,
  max_hours,
  departament
)

GroupChatMessages(
  message_id,
  sender_id,
  group_id,
  message_text,
  timestamp
)

ChatMessages(
  message_id,
  sender_id,
  group_id,
  message_text,
  timestamp
)
```

## My Likely Contributions

Based on the repository contents and commit history, likely contributions include:

- Designed and implemented the JavaFX desktop application structure.
- Built login and registration flows using FXML controllers.
- Added role-based navigation for students, professors, and administrators.
- Integrated the application with MySQL through JDBC.
- Implemented CRUD-style operations for users and courses.
- Created domain model classes for university users, courses, professors, students, administrators, grades, and chat messages.
- Added searchable JavaFX tables using observable collections, filtered lists, and sorted lists.
- Implemented group chat persistence and chat history loading.
- Added administrator dialogs for creating and editing user records.

These contributions are inferred from the codebase itself and do not assume production usage or business impact.

## Setup Instructions

### Prerequisites

- JDK 21 installed and `JAVA_HOME` configured.
- Maven, or the included Maven Wrapper.
- MySQL server running locally.
- A MySQL database named `proiect1`, or an update to `DatabaseConnection.java` with your database name.
- A compatible MySQL JDBC driver available on the runtime classpath.

### Configure the Database Connection

The current connection settings are hard-coded in `src/main/java/sample/DatabaseConnection.java`:

```java
String databaseName = "proiect1";
String databaseUser = "root";
String databasePassword = "";
String url = "jdbc:mysql://localhost:3306/" + databaseName;
```

Update these values for your local MySQL setup before running the application.

### Add the MySQL JDBC Driver

The code loads `com.mysql.cj.jdbc.Driver`, but `pom.xml` does not currently declare the MySQL Connector/J dependency. Add a compatible dependency to `pom.xml`, for example:

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version><!-- use a compatible version --></version>
</dependency>
```

### Verify JavaFX Entry Point

The real application entry point is:

```text
sample.Main
```

The JavaFX Maven plugin currently points to a generated/default class name:

```xml
<mainClass>com.example.demo/sample.HelloApplication</mainClass>
```

Before running with Maven, update it to the real main class:

```xml
<mainClass>sample.Main</mainClass>
```

### Verify FXML Resources

Several FXML files are currently stored under `src/main/java/sample`. For Maven-based execution, JavaFX resources are usually placed under `src/main/resources/sample` so they are copied to the runtime classpath.

Also note that the controllers reference additional FXML files that are not present in the repository snapshot:

- `ProfInterface.fxml`
- `AdminInterface.fxml`
- `AddUserDialog.fxml`
- `EditUserDialog.fxml`
- `ViewCourseDialog.fxml`

These files need to be added or restored for the full role-based UI to run successfully.

### Run the Application

After configuring Java, MySQL, the JDBC dependency, the JavaFX main class, and the FXML resources:

```bash
# Windows
.\mvnw.cmd clean javafx:run

# macOS/Linux
./mvnw clean javafx:run
```

From an IDE, run `sample.Main` after ensuring the FXML files and database driver are available on the classpath.

## Technical Challenges Solved

- **Role-based desktop navigation**: The login controller determines the logged-in user's role and loads a different scene for each role.
- **JavaFX and database integration**: Controllers translate SQL result sets into JavaFX `ObservableList` data for `TableView` and `ListView` components.
- **User administration workflow**: The administrator controller combines table selection, form dialogs, SQL inserts/updates/deletes, and UI refresh logic.
- **Searchable user directory**: Student and professor interfaces implement live filtering and sorting over user data.
- **Session context passing**: The logged-in `User` object is passed from the login controller into role-specific controllers so profile data can be loaded.
- **Persistent group messaging**: Chat messages are saved to MySQL and loaded back with sender information using joins against the `Users` table.
- **Multi-role domain modeling**: The code separates user, professor, student, administrator, course, grade, and chat concepts into dedicated model classes.

## Possible Improvements

- Move database credentials out of source code and into environment variables or a configuration file.
- Add SQL migration scripts and seed data for the expected MySQL schema.
- Declare the MySQL Connector/J dependency directly in `pom.xml`.
- Fix the JavaFX Maven plugin `mainClass` so Maven runs `sample.Main`.
- Move FXML files into `src/main/resources/sample` or configure Maven to copy FXML resources from the Java source folder.
- Restore or add the missing FXML files referenced by the controllers.
- Replace all string-concatenated SQL with `PreparedStatement` to reduce SQL injection risk.
- Hash passwords instead of storing and comparing plain text values.
- Replace hard-coded chat values such as `groupId = 901` and `userId = 5` with data from the logged-in user/session.
- Complete grade persistence and the course-student viewing workflow, which currently contain placeholder comments.
- Add unit tests for validation logic and integration tests for database-backed controllers.
- Introduce DAO/service layers for users, courses, and chat to reduce SQL duplication across controllers.
- Normalize file encoding and Romanian UI/comment text, since some comments show encoding artifacts.

## CV-Ready Summary

Built a JavaFX and MySQL desktop application for university management, featuring role-based login, user registration, administrator user/course management, searchable student/professor views, profile data display, and persistent group chat. Implemented Java controllers, FXML-based UI screens, JDBC database operations, and domain models for users, courses, academic roles, grades, and messages.
