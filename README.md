# KTU Library Automation

🔗 **[Web demo](https://aesaglik.com/projects/launch/KtuLibraryAutomation)**: a simplified React prototype. The original Java Swing app in this repo has a different design and more features.

▶️ **[Video](https://www.youtube.com/watch?v=j3VNEXwUeqE&t=3s)** · 💼 **[LinkedIn post](https://www.linkedin.com/posts/ahmeteminsaglik_java-swing-mysql-activity-7066338118940991488-p1bJ?utm_source=share&utm_medium=member_desktop)**

A desktop app for running a small library: students, books, lending and fines. I built it in 2020 and donated it to the library of KTU Of Technology Faculty. The interface is written by hand in Java Swing, without a drag and drop builder.

<img src="Images%20from%20application/4.png" alt="Main page, where books are lent to students">

## Features

- Register, update, search and remove students and books
- Lend and return books by barcode, up to 3 books per student
- Extend the return date
- Calculate fines for late returns
- Send e-mail reminders before the return date
- Create the database and its tables on the first start

## Technologies

Java 8, Swing, MySQL (JDBC), JavaMail

## Run

You need JDK 8, NetBeans and MySQL. MySQL must run on `localhost:3306` with the user `root` and an empty password, which is the default in XAMPP.

1. Clone the project and open it in NetBeans:

   ```
   git clone https://github.com/AhmetEminSaglik/KTU-Library-First_Automation.git
   ```

2. Start MySQL.
3. Run `Business.Main`. The app creates the `library` database.
4. Log in with the username `1` and the password `1`.

To send e-mails, write your own Gmail address and app password in `src/Logic/JavaMailUtil.java`.

## Screenshots

<table>
<tr><td width="50%"><img src="Images%20from%20application/3.png" alt="Login"><br>Login</td><td width="50%"><img src="Images%20from%20application/5.png" alt="Add a book"><br>Add a book</td></tr>
<tr><td width="50%"><img src="Images%20from%20application/6.png" alt="Warning when the barcode is already registered"><br>Warning when the barcode is already registered</td><td width="50%"><img src="Images%20from%20application/7.png" alt="Add a student"><br>Add a student</td></tr>
<tr><td width="50%"><img src="Images%20from%20application/8.png" alt="Error when a field is empty"><br>Error when a field is empty</td><td width="50%"><img src="Images%20from%20application/9.png" alt="Book list and search"><br>Book list and search</td></tr>
</table>

<details>
<summary>More screenshots</summary>

<table>
<tr><td width="50%"><img src="Images%20from%20application/10.png" alt="Lending a book"><br>Lending a book</td><td width="50%"><img src="Images%20from%20application/12.png" alt="Extend the return date"><br>Extend the return date</td></tr>
<tr><td width="50%"><img src="Images%20from%20application/13.png" alt="Student page with borrowed books"><br>Student page with borrowed books</td><td width="50%"><img src="Images%20from%20application/14.png" alt="Student list"><br>Student list</td></tr>
<tr><td width="50%"><img src="Images%20from%20application/15.png" alt="Fine payment"><br>Fine payment</td><td width="50%"><img src="Images%20from%20application/16.png" alt="Update a book"><br>Update a book</td></tr>
<tr><td width="50%"><img src="Images%20from%20application/19.png" alt="Change the manager username and password"><br>Change the manager username and password</td><td width="50%"><img src="Images%20from%20application/20.png" alt="Remove a student. Not possible with a borrowed book or a fine."><br>Remove a student. Not possible with a borrowed book or a fine.</td></tr>
<tr><td width="50%"><img src="Images%20from%20application/22.png" alt="Return a book"><br>Return a book</td><td width="50%"><img src="Images%20from%20application/1.png" alt="Message when MySQL is not running"><br>Message when MySQL is not running</td></tr>
<tr><td width="50%"><img src="Images%20from%20application/2.png" alt="Database created on the first start"><br>Database created on the first start</td></tr>
</table>

</details>
