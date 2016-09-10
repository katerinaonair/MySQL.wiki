Welcome to the MySQL wiki!

# This page has solutions of basic MySQL questions

  `STATION
     +-------------+------------+
     | Field       |   Type     |
     +-------------+------------+
     | ID          | INTEGER    |
     | CITY        | VARCHAR(21)|
     | STATE       | VARCHAR(2) |
     | LAT_N       | NUMERIC    |
     | LONG_W      | NUMERIC    |
     +-------------+------------+ ` 

1) Let NUM be no. of cities and NUM unique be no. of unique cities, then write a query to print the value of NUM - NUMunique
    
    SELECT COUNT(CITY)-COUNT(UNIQUE CITY) FROM STATION;

2) Query the two cities in STATION with the shortest and longest CITY names, as well as their respective lengths (i.e.: number of characters in the name). If there is more than one smallest or largest city, choose the one that comes first when ordered alphabetically.

    SELECT city || ' ' || LENGTH FROM
    (SELECT city , LENGTH(city) AS LENGTH FROM station WHERE LENGTH(city) =
    (SELECT MAX(LENGTH(city)) FROM station) ORDER BY city ) WHERE ROWNUM <= 1
    UNION
    SELECT city || ' ' || LENGTH FROM
    (SELECT city , LENGTH(city) AS LENGTH FROM station WHERE LENGTH(city) =
    (SELECT MIN(LENGTH(city)) FROM station) ORDER BY city ) WHERE ROWNUM <= 1;

3) Query the list of CITY names starting with vowels (a, e, i, o, u) from STATION. Your result cannot contain duplicates.
    
    SELECT DISTINCT CITY FROM STATION WHERE REGEXP_LIKE(LOWER(city), '^[aeiou].') ORDER BY CITY;

4) Query the list of CITY names ending with vowels (a, e, i, o, u) from STATION. Your result cannot contain duplicates.
   
    SELECT DISTINCT CITY FROM STATION WHERE REGEXP_LIKE(LOWER(city), '.[aeiou]$') ORDER BY CITY;

5) Query the list of CITY names from STATION which have vowels (i.e., a, e, i, o, and u) as both their first and last characters. Your result cannot contain duplicates.
    
    SELECT DISTINCT CITY FROM STATION WHERE REGEXP_LIKE(LOWER(city), '.[aeiou]$') AND REGEXP_LIKE(LOWER(city), '^[aeiou].') ORDER BY CITY;

6) Query the list of CITY names from STATION that do not start with vowels. Your result cannot contain duplicates.
    
     SELECT DISTINCT CITY FROM STATION WHERE NOT REGEXP_LIKE(LOWER(city), '^[aeiou].') ORDER BY CITY;

7) Query the list of CITY names from STATION that either do not start with vowels or do not end with vowels. Your result cannot contain duplicates.

    SELECT DISTINCT city
    FROM station
    WHERE REGEXP_LIKE(LOWER(city), '(^[^aeiou].|.*[^aeiou]$)')
    ORDER BY CITY;

8) Query the list of CITY names from STATION that do not start with vowels and do not end with vowels. Your result cannot contain duplicates.

    SELECT DISTINCT CITY
    FROM STATION
    WHERE (NOT (CITY LIKE 'A%' OR CITY LIKE 'E%' OR CITY LIKE 'I%' OR CITY LIKE 'O%' OR CITY LIKE 'U%')) 
	   AND 
	  (NOT (CITY LIKE '%a' OR CITY LIKE '%e' OR CITY LIKE '%i' OR CITY LIKE '%o' OR CITY LIKE '%u'))
    ORDER BY CITY;

+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
The STUDENTS table is described as follows: 

'STUDENTS
     +-------------+------------+
     | Field       |   Type     |
     +-------------+------------+
     | ID          | INTEGER    |
     | NAME        | STRING     |
     | MARKS       | INTEGER    |
     +-------------+------------+'

1) Query the Name of any student in STUDENTS who scored higher than  Marks. Order your output by the last three characters of each name. If two or more students both have names ending in the same last three characters (i.e.: Bobby, Robby, etc.), secondary sort them by ascending ID.

    select name from students where marks > 75 order by right(name,3),id ASC;

2) Write a query that prints a list of employee names (i.e.: the name attribute) from the Employee table in alphabetical order.

     SELECT name FROM Employee ORDER BY name ASC;

