# -Aggregate-Functions-and-Grouping
# in this task i have created a database named as school in which a table 'Exam_Result' from which i have performed commands like sum, avg, count, group by, having to fetch data .

create database school;
use school;

create table Exam_Result(
class_name varchar(5),
Section varchar(2),
subject_name varchar(10),
No_Passtudents int,
No_Failstudents int );

Insert into Exam_Result(class_name,Section,subject_name,No_Passtudents,No_Failstudents) values
('1st','A','English','60','30'),('1st','B','Hindi','80','40'),('1st','A','Hindi','65','25'),('1st','B','English','105','15'),
('2nd','A','English','40','30'),('2nd','A','Hindi','55','15'),('2nd','B','English','40','10'),('2nd','B','Hindi','33','17'),
('3rd','A','English','50','13'),('3rd','A','Hindi','43','20'),('3rd','B','English','55','20'),('3rd','B','Hindi','63','12'),
('4th','A','English','83','17'),('4th','A','Hindi','65','35'),('4th','B','English','90','15'),('4th','B','Hindi','87','18'),
('5th','A','English','47','18'),('5th','A','Hindi','40','25'),('5th','B','English','35','20'),('5th','B','Hindi','38','17');

select class_name, avg(No_Passtudents) from Exam_Result group by class_name ;
select count(class_name) from Exam_Result group by Section having avg(No_Passtudents)> 40;
select class_name, avg(No_Passtudents) from Exam_Result group by class_name;

select class_name, sum(No_Passtudents), sum(No_Failstudents)from Exam_Result  group by class_name;

