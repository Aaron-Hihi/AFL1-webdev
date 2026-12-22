# Student Enrollment Manager

A PHP and MySQL exercise that links students to courses through enrollment records. The three files in [W1_MVC](W1_MVC) separate the page, request handlers and data models.

## Local setup

1. Use PHP with MySQLi enabled and an isolated MySQL database. Review the connection settings and SQL in [controller.php](W1_MVC/controller.php) before starting.
2. Prepare the `mahasiswa`, `mata_kuliah` and `enrollments` tables to match the queries. The repository does not include a database installer.
3. From the repository root, run `php -S 127.0.0.1:8000 -t W1_MVC` and visit http://127.0.0.1:8000/view.php.

## Try it

Add a fictional student and a course, then link them through an enrollment. Follow the request from [view.php](W1_MVC/view.php) to the controller and compare the fields with [model.php](W1_MVC/model.php). Use sample data for this local exercise.
