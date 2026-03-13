# 🎓 Student Management System

A console-based Java application to manage student records using **Core Java**, **JDBC**, and **Oracle SQL**. Built following Object-Oriented Programming principles with a clean DAO + MVC style architecture.

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| Java (Core) | Application logic |
| JDBC | Database connectivity |
| Oracle SQL | Data storage & retrieval |
| Eclipse IDE | Development environment |
| Git & GitHub | Version control |

---

## 📁 Project Structure

```
StudentManagement/
├── src/
│   ├── db/
│   │   └── DBConnection.java       # Oracle DB connection using JDBC
│   ├── model/
│   │   └── Student.java            # Student entity class (OOP Model)
│   ├── dao/
│   │   └── StudentDAO.java         # All CRUD database operations
│   └── main/
│       └── Main.java               # Main menu & user interaction
```

---

## ⚙️ Features

- ✅ Add new student records
- ✅ View all students
- ✅ Update existing student details
- ✅ Delete student by ID
- ✅ Auto table creation on first run
- ✅ Clean console-based menu system

---

## 🚀 How to Run

### Prerequisites
- Java JDK 8 or above
- Oracle Database (XE or higher)
- Oracle JDBC Driver (`ojdbc8.jar`)
- Eclipse IDE

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/vemulahemanth/student-management-system.git
   ```

2. **Open in Eclipse**
   - File → Import → Existing Projects into Workspace
   - Select the cloned folder

3. **Add Oracle JDBC Driver**
   - Right click project → Build Path → Add External JARs
   - Select your `ojdbc8.jar` file

4. **Configure Database**
   - Open `src/db/DBConnection.java`
   - Update your Oracle DB credentials:
   ```java
   private static final String URL = "jdbc:oracle:thin:@localhost:1521:XE";
   private static final String USER = "your_username";
   private static final String PASSWORD = "your_password";
   ```

5. **Run the project**
   - Right click `Main.java` → Run As → Java Application

---

## 💻 Sample Output

```
===== Student Management System =====
1. Add Student
2. View All Students
3. Update Student
4. Delete Student
5. Exit
Choose option: 1

Enter ID: 101
Enter Name: Hemanth Vemula
Enter Branch: CSE
Enter CGPA: 7.8
Student added successfully!

===== Student Management System =====
Choose option: 2

--- Student Records ---
ID: 101 | Name: Hemanth Vemula | Branch: CSE | CGPA: 7.8
ID: 102 | Name: Ravi Kumar | Branch: ECE | CGPA: 8.2
```

---

## 📐 Architecture

This project follows a clean **3-Layer Architecture**:

```
Main.java (UI Layer)
    ↓
StudentDAO.java (Data Access Layer)
    ↓
DBConnection.java (Database Layer)
    ↓
Oracle SQL Database
```

---

## 👨‍💻 Author

**Hemanth Vemula**  
Java Backend Developer  
📧 vemulahemanth194509@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/vemula-hemanth)  
⌨ [GitHub](https://github.com/vemulahemanth)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
