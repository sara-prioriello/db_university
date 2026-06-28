-- 1.Selezionare tutti gli studenti nati nel 1990 (160)
select * from `students` where `date_of_birth` like '1990%';
-- 2.Selezionare tutti i corsi che valgono più di 10 crediti (479)
select * from `courses` where `cfu` > '10';
-- 3.Selezionare tutti gli studenti che hanno più di 30 anni
select * from `students` where `date_of_birth`> 1996;
-- 3.Selezionare tutti i corsi del primo semestre del primo anno di un qualsiasi corso di
 -- laurea (286)
select * from `courses` where `period`= 'I semestre' and `year`= '1';
-- 5.Selezionare tutti gli appelli d'esame che avvengono nel pomeriggio (dopo le 14) del
 -- 20/06/2020 (21)
 select * from `exams` where `hour` > '14:00:00' and `date`= '2020-06-20';
-- 6.Selezionare tutti i corsi di laurea magistrale (38)
select * from `degrees` where `level`= 'magistrale';

-- 7.Da quanti dipartimenti è composta l'università? (12)
select count(*)  from  `departments`;

-- 8.Quanti sono gli insegnanti che non hanno un numero di telefono? (50)
select count(*)  from  `teachers` where `phone` is NULL;

-- 9.Contare quanti iscritti ci sono stati ogni anno
SELECT COUNT(`id`) AS `total_student`, YEAR(`enrolment_date`) as `enrolment_year`
FROM `students`
GROUP BY `enrolment_year`;

-- 10.Contare gli insegnanti che hanno l'ufficio nello stesso edificio
SELECT COUNT(`id`) AS `teacher_near`, `office_address` as `office_position`
FROM `teachers`
GROUP BY `office_address`;

-- 11.Calcolare la media dei voti di ogni appello d'esame
SELECT avg(`vote`) AS `avg_vote`
FROM `exam_student`
Group by `exam_id`;
-- 12.Contare quanti corsi di laurea ci sono per ogni dipartimento
SELECT COUNT(`id`) AS `total_courses`, `department_id` as `department`
FROM `degrees`
Group by `department_id`;