SQL is a programming language designed to manipulate and manage data stored in relational databases. A relational database is a database that organizes information into one or more tables.

#BASICS
##CREATE A TABLE
Commands in SQL are named clauses and always spelled in capitals (below CREATE TABLE)
Parameters are lists of columns, values, data types etc (below columns)

```sql
CREATE TABLE table_name (
    column_1 data_type, 
    column_2 data_type, 
    column_3 data_type
  );
```
Example:
```sql
CREATE TABLE celebs (id INTEGER, name TEXT, age INTEGER);
```

##ADD ROW TO A TABLE
```sql
INSERT INTO celebs (id, name, age) 
VALUES (1, 'Justin Bieber', 21);
```
You need to identify the columns first

##VIEW CONTENT OF A TABLE
Select all
```sql
SELECT * 
FROM celebs;
```
Select specific column
```sql
SELECT name 
FROM celebs;
```

##EDIT ROWS
```sql
UPDATE celebs 
SET age = 22 
WHERE id = 1; 
```
Will update column age where column with name "id" = 1

#ADD COLUMN TO A TABLE
```sql
ALTER TABLE celebs ADD COLUMN twitter TEXT; 
```
Again it will need the data type (like when creating table)

#DELETE ROWS
where value in column twitter is NULL
```sql
DELETE FROM celebs 
WHERE twitter IS NULL;
```

#QUERIES
##Select more columns from a table
```sql
SELECT name, imdb_rating 
FROM movies;
```
##Select a column but only return unique values
```sql
SELECT DISTINCT genre 
FROM movies;
```
##Filter (WHERE)
```sql
SELECT * 
FROM movies 
WHERE imdb_rating > 8;
```
###Compare similar values
```sql
SELECT * 
FROM movies
WHERE name LIKE 'Se_en';
```
The _ means you can substitute any individual character here without breaking the pattern.
```sql
SELECT * 
FROM movies
WHERE name LIKE '%man%';
```
% is a wildcard character that matches zero or more missing letters in the pattern.

##BETWEEN
```sql
SELECT * 
FROM movies
WHERE name BETWEEN 'A' AND 'J';
```
```sql
SELECT * 
FROM movies
WHERE year BETWEEN 1990 AND 2000;
```

##Multiple filters
```sql
SELECT *
FROM movies
WHERE year BETWEEN 1990 AND 200
AND genre = "comedy";
```