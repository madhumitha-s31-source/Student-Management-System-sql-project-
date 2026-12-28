# Student-Management-System-sql-project-
Its a project about the student managements about their studies, marks ,etc..,.

create database StudentManagement;
use StudentManagement;
create table Students(s_id int primary key,s_name varchar(20),email varchar(30),city varchar(40),age int);
insert into Students values(1,'arun','arun31@gmail.com','chennai',25),(2,'mani','mani45@gmail.com','karur',29),(3,'prabhu','prabhu56@gmail.com','bangarpet',28),
(4,'saranya','sarany34@gmail.com','chennai',24),(5,'madhumitha','madhu31@gmail.com','dindugul',22);
select * from Students;
create table Marks(m_id int primary key,s_id int,subject varchar(20),marks int,FOREIGN KEY(s_id) REFERENCES Students(s_id));
INSERT INTO Marks
VALUES
(101, 1, 'SQL', 85),
(102, 1, 'Python', 78),
(103, 2, 'SQL', 90),
(104, 2, 'Python', 88),
(105, 3, 'SQL', 70),
(106, 3, 'Python', 75),
(107, 4, 'SQL', 95),
(108, 4, 'Python', 92),
(109, 5, 'SQL', 65),
(110, 5, 'Python', 72);
select * from Students;
select * from Students where city='chennai';
select * from Students where age < 25;
select * from Students where age > 26;
SELECT 
    s.s_name,
    m.subject,
    m.marks
FROM Students s
JOIN Marks m
ON s.s_id = m.s_id;
select s_id,avg(marks) as average_marks from Marks group by s_id;
select max(marks) as highest_marks from Marks;
select min(marks) as lowest_marks from Marks;
SELECT 
    s.s_name,
    m.subject,
    m.marks
FROM Students s
JOIN Marks m
ON s.s_id = m.s_id
where m.marks > 80;
SELECT 
    s.s_name,
    SUM(m.marks) AS Total_Marks
FROM Students s
JOIN Marks m
ON s.s_id = m.s_id
GROUP BY s.s_name;
SELECT 
    s.s_name,
    AVG(m.Marks) AS Average_Marks
FROM Students s
JOIN Marks m
ON s.s_id = m.s_id
GROUP BY s.s_name
ORDER BY Average_Marks DESC;
SELECT 
    s.s_name,
    AVG(m.Marks) AS Average_Marks
FROM Students s
JOIN Marks m
ON s.s_id = m.s_id
GROUP BY s.s_name
ORDER BY Average_Marks ASC;

