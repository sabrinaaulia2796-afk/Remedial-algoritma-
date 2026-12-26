# SQL CHECK, SQL DEFAULT SQL CREATE INDEX

**1. SQL CHECK** 

SQL Check, adalah perinta/batasan dalam sql yang dipakai untuk memastikan data yang dimasukkan ke dalam suatu kolom memenuhi kondisi tertentu. CHECK memeriksa apakah datanya memenuhi kondisi TRUE (benar) atau FALSE (salah), kalau data memenuhi kondisi TRUE data bisa dijalankan, kalau data memenuhi kondisi FALSE proses INSERT/UPDATE nya dibatalkan dan error. 

**Check constraint pada CREATE TABLE**

Perintah dibawah dipakai untuk membuat CHECK Constraint pada kolom "Age" saat tabel "Persons" dibuat. Dicontoh, Check constraint berfungsi untuk memastikan nilai pada kolom "Age" harus mempunyai nilai 18 atau lebih. (Contoh pada web di bawah ini)

CREATE TABLE Persons 

	ID int PRIMARY KEY, 
	
	LastName varchar(255) NOT NULL,

	FirstName varchar(255),

	Age int CHECK (Age >=18)

);

**Memberikan nama pada CHECK Constraint**

Check constraint juga bisa diberikan nama dan menentukan constraint beberapa kolom, gunakan sintaks SQL di bawah ini : 

CREATE TABLE Persons (

		ID int PRIMARY KEY,

		LastName varchar(255) NOT NULL, 

		FirstName varchar(255),

		Age int, 

		City varchar(255)

		Constraint chk_PersonAge

		CHECK (Age >= 18 AND City = 'Sandnes')

);

