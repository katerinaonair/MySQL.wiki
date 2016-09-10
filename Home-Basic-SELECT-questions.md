Welcome to the MySQL wiki!

# This page has solutions of basic MySQL questions

  > STATION
>     +-------------+------------+
>     | Field       |   Type     |
>     +-------------+------------+
>     | ID          | INTEGER    |
>     | CITY        | VARCHAR(21)|
>     | STATE       | VARCHAR(2) |
>     | LAT_N       | NUMERIC    |
>     | LONG_W      | NUMERIC    |
>     +-------------+------------+ 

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