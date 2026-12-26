# Java-Library-Management-System
Simple library management system made using Java Swing, JDBC and SQLite
Library Management System
A desktop mini project in Java Swing + JDBC + SQLite. A librarian logs in, manages books and students,
issues and returns books, and gets fines and reports automatically.
Module (from the PPT)	Where it is in the program
Admin login	Login window (`LoginFrame`)
Book management	Books tab: add, update, delete, search
Student management	Students tab: add, update, delete, search, borrowing history
Issue / return	Issue / Return tab: 14-day due date, stock updates, Rs. 2/day fine
Search & reports	Search & Reports tab: summary numbers and 4 ready-made reports
---
1. How to run it
You need only one thing: a JDK, version 11 or newer (the JDK, not just the JRE; for example Temurin from adoptium.net).
There is no database server to install, no password and no account. The database driver is already in the `lib` folder,
and the database file `library.db` is created automatically the first time you start the program.
Build.
Windows: double-click `build.bat`
Linux / macOS: `./build.sh`
Run.
Windows: double-click `run.bat`
Linux / macOS: `./run.sh`
Log in with `admin` / `admin123`.
The first start also fills the database with demo books, students and issues (one overdue book, so the fine
can be shown). Want to start again from scratch? Close the program and delete `library.db`; a fresh one is made next time.
Want an empty library instead of demo data? Set `db.sample\\\\\\\_data=false` in `db.properties` before the first run.
IDE users (IntelliJ / Eclipse / NetBeans / VS Code): open the folder, mark `src/main/java` as the source folder,
add every JAR in `lib` to the classpath, and run `com.library.Main` from the project folder so `db.properties`
and `library.db` are found.
---
2. How the tech stack works (simple version)
There are four pieces. Think of a real library:
Piece	What it is	Library comparison	In this project
Java Swing	Java's built-in toolkit for desktop windows, buttons and tables	The front desk: the screens and buttons the librarian sees	`ui` package: `LoginFrame`, `BookPanel`, `IssueReturnPanel`...
DAO classes (plain Java)	Data Access Object: one class per table that holds all the SQL and all the rules	The librarian's brain: knows "14 days, Rs. 2 fine, max 3 books" and how to look things up	`BookDAO`, `StudentDAO`, `IssueDAO`, `AdminDAO`
JDBC	Java's standard way (`java.sql`) to talk to a database. The driver JAR (sqlite-jdbc) does the actual translating	The telephone line between the front desk and the record room	`DBConnection` + the JAR in `lib`
SQLite	A small database engine that lives inside the program and keeps everything in one file. Stores data in tables and answers SQL	The record room: the registers that never get lost	file `library.db` with tables `books`, `students`, `issues`, `admins`
The golden rule: each piece only talks to its neighbour. The screen never writes SQL, and the database
never knows about buttons. That is why this is called a layered (3-tier) design.
What happens when the librarian clicks "Issue Book"
```
 Swing screen          DAO (rules + SQL)            JDBC + driver           SQLite file
 ────────────          ─────────────────            ─────────────           ─────
 1. click button
 2. read student \\\\\\\& book
    from the drop-downs
 3. issueDAO.issueBook(...) ─►  4. open connection ─────────────► open library.db
                                5. START TRANSACTION  ───────────────────► takes the database's write lock
                                6. check stock (SELECT) ──────────────────► (write lock already held, see below)
                                7. INSERT into issues  ───────────────────► saves the issue + due date
                                8. UPDATE books: stock - 1 ───────────────► stock reduced
                                9. COMMIT  ───────────────────────────────► all changes made permanent
 10. show "Issued. Due: ..." ◄── returns the due date
 11. reload the table  ─────►  SELECT ... JOIN ... ──────────────────────► rows come back into the JTable
```
If anything goes wrong in steps 6 to 8 (no copies left, student already has the book, database error),
the DAO calls ROLLBACK, so nothing is saved, and throws a `LibraryException` with a plain-English
message that the screen shows in a dialog.
The four ideas worth remembering (these are the viva questions)
PreparedStatement and `?`: values are sent separately from the SQL text, so a student named
`Robert'); DROP TABLE books;--` cannot break the query. This is protection against SQL injection.
Transaction (commit / rollback): "issue a book" is really 2 changes (new issue row and stock minus 1).
A transaction makes them all-or-nothing, so the stock number can never disagree with the issue records.
The write lock (`transaction\\\\\\\_mode=IMMEDIATE`): a transaction takes SQLite's write lock the moment it starts
(set in `DBConnection`). If two librarians press Issue for the last copy at the same moment, the second one waits
its turn, then sees "no copies left". (Bigger databases like MySQL or PostgreSQL lock just one row with
`SELECT ... FOR UPDATE`; SQLite locks the whole file, which is fine for a library desk.)
Foreign keys: `issues.student\\\\\\\_id` and `issues.book\\\\\\\_id` point to real rows. The database itself refuses to delete
a book or student that has borrowing history, so the history is never lost.
Why these choices
Swing ships with the JDK, so there is nothing to install and it works on Windows, Linux and macOS.
Plain JDBC (no framework) shows exactly what happens at every step, which is ideal for learning
and for explaining in a viva.
SQLite is a real SQL database (tables, relationships, transactions, constraints) with nothing to install: the whole
database is one file. For a bigger library you would move to a server database such as MySQL or PostgreSQL; only
`DBConnection`, `DatabaseSetup` and a few SQL details would change, because the layered design keeps SQL out of the screens.
---
3. Project structure
```
LibraryManagementSystem/
├── database/
│   ├── schema.sql            the tables, for reading (the program creates them itself)
│   └── sample\\\\\\\_data.sql       the demo data, for reading (the program loads it itself)
├── lib/                      sqlite-jdbc (the database driver) + 2 small logging jars, already here
├── library.db                the database file (appears after the first run)
├── src/main/java/com/library/
│   ├── Main.java             starts the program
│   ├── config/AppConfig.java loan days (14), fine per day (Rs. 2), max books (3)
│   ├── db/DatabaseSetup.java creates the tables + demo data on the first run
│   ├── db/DBConnection.java  opens the database using db.properties, turns on foreign keys + the write lock
│   ├── model/                Book, Student, IssueRecord   (plain data holders)
│   ├── dao/                  BookDAO, StudentDAO, IssueDAO, AdminDAO   (SQL + rules)
│   ├── exception/            LibraryException   (friendly error messages)
│   ├── util/                 Validator (input checks), PasswordUtil (SHA-256)
│   └── ui/                   LoginFrame, MainFrame, BookPanel, StudentPanel,
│                             IssueReturnPanel, ReportPanel, UiUtil
├── db.properties             database file name, demo data on/off
├── build.sh / build.bat      compile
├── run.sh / run.bat          start
└── pom.xml                   optional, for Maven users
```
Database tables
Table	Columns
`students`	student_id (PK), name, email, department, phone
`books`	book_id (PK), title, author, isbn (UNIQUE), total_copies, available_copies
`issues`	issue_id (PK), student_id (FK), book_id (FK), issue_date, due_date, return_date (NULL until returned), fine
`admins`	admin_id (PK), username (UNIQUE), password_hash (SHA-256)
`available\\\\\\\_copies = total\\\\\\\_copies - (copies currently issued)` is always true. The program keeps it that way.
Library rules (change them in `AppConfig.java`)
Rule	Value
Loan period	14 days from the issue date
Fine	Rs. 2 for every day after the due date (returning on the due date = no fine)
Limit	3 books per student at a time
Duplicates	a student cannot hold two copies of the same book
Stock	a book with 0 available copies cannot be issued
Deleting	a book or student with any issue history cannot be deleted
---
4. Where the code differs from your PPT (update the slides or be ready to explain)
A fourth table, `admins`. Slide 4 shows 3 tables, but the login needs somewhere to keep usernames and
password hashes.
Dates are calculated in Java (`LocalDate.now().plusDays(14)`) and passed into the SQL as values, instead of
`CURDATE()` / `DATE\\\\\\\_ADD(...)` in the SQL shown on slide 5. The result is identical. This way the fine logic can be
tested by "moving the clock" forward.
Two extra rules: max 3 books per student, and no duplicate copy of the same book for one student.
Two librarians, one last copy: the transaction takes the database's write lock when it starts, so the second
librarian waits and then sees "no copies left". (This is what `SELECT ... FOR UPDATE` does on MySQL / PostgreSQL.)
The database is SQLite, not MySQL. On slides 1 and 3 change "MySQL" to "SQLite" and "mysql-connector-j" to
"sqlite-jdbc driver". The tables on slide 4 are the same; SQLite stores dates as text (`2026-12-16`).
Everything else on slides 2, 3 and 5 (Swing, `BookDAO` / `StudentDAO` / `IssueDAO`, JDBC with
`PreparedStatement`, `setAutoCommit(false)` / `commit` / rollback, `return\\\\\\\_date` NULL = borrowed,
fine = late days x Rs. 2) is implemented as shown.
---
5. Five-minute demo script
Login: try a wrong password first (error message), then `admin` / `admin123`.
Books: search "java"; add a book; add the same ISBN again to show the duplicate error.
Students: add a student with a 9-digit phone number (validation error), then a correct one. Select
Aarav Sharma and click View Borrowing History.
Issue / Return: issue a book and point out the due date; note the red overdue row (Head First Java; the demo
data makes it 6 days late, Rs. 12, on the day you load it, and it grows by Rs. 2 each day after that); select it
and Return to show the fine; return another one on time for "No fine".
Search & Reports: show the summary boxes, then the Overdue, Return History & Fines and Out of Stock reports.
6. Troubleshooting
Message	Fix
`'javac' is not recognized` / `javac was not found` (Windows)	You need a JDK (not just a JRE), version 11 or newer, e.g. Temurin from adoptium.net. After installing, open a new Command Prompt and check `javac -version`.
The `.bat` window opens and closes instantly (older copies)	Open Command Prompt, `cd` into the project folder and type `build.bat`, so the message stays on screen. The current `.bat` files pause at the end.
`SQLite JDBC driver not found`	The `.jar` files in `lib` are missing or the IDE's classpath does not include them. Use the zip as it came.
`Could not open the database file`	The project folder is read-only (for example, run straight from inside the zip). Extract the zip first.
`database is locked`	Another copy of the program is saving at the same moment. Close the extra copy and try again.
`Invalid username or password`	Default is `admin` / `admin123`. There is no change-password screen. To reset everything, close the program and delete `library.db`.
The demo data is missing, or the overdue book is gone	`library.db` already existed before the demo data was set up. Close the program, delete `library.db` and start it again.
7. Future scope (from your slides)
Barcode / QR scanning, e-mail / SMS due reminders, separate librarian and student logins, PDF / Excel export of reports.
For a real deployment, replace SHA-256 with a salted hash such as bcrypt.
