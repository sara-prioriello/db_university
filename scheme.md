# Database Schema

Modellizzare la struttura di un database per memorizzare tutti i dati riguardanti una università:
sono presenti diversi Dipartimenti (es.: Lettere e Filosofia, Matematica, Ingegneria ecc.);
ogni Dipartimento offre più Corsi di Laurea (es.: Civiltà e Letterature Classiche, Informatica, Ingegneria Elettronica ecc..)
ogni Corso di Laurea prevede diversi Corsi (es.: Letteratura Latina, Sistemi Operativi 1, Analisi Matematica 2 ecc.);
ogni Corso può essere tenuto da diversi Insegnanti;
ogni Corso prevede più appelli d'Esame;
ogni Studente è iscritto ad un solo Corso di Laurea;
ogni Studente può iscriversi a più appelli di Esame;
per ogni appello d'Esame a cui lo Studente ha partecipato, è necessario memorizzare il voto ottenuto, anche se non sufficiente.


## Database name
- db_university

## Tables
- Departments
- Degree courses
- Courses
- Teachers
- Exams
- Students

## Departments
- id BIGINT UNSIGNED NN UNIQUE AI PK
- name VARCHAR(100)
- address VARCHAR(255)

## Degree courses
- id BIGINT UNSIGNED NN UNIQUE AI PK
- name VARCHAR(100)
- departments_id BIGINT UNSIGNED KF

## Courses
- id BIGINT UNSIGNED NN UNIQUE AI PK
- name VARCHAR(100)
- cfu TINYINT
- degree_courses_id BIGINT UNSIGNED KF

## Teachers
- id BIGINT UNSIGNED NN UNIQUE AI PK
- name VARCHAR(100)
- lastname VARCHAR(100)
- email VARCHAR(100)
- degree_id BIGINT UNSIGNED KF
