# Nesting Subqueries and MERGE in a Pet Grooming Database

## Objective
This project uses SQL subqueries and the MERGE statement to answer business questions about a pet grooming database. The database tracks customers, their pets, groomers, appointments, and the services charged for each visit. The first six queries use subqueries in the WHERE, FROM, GROUP BY and HAVING clauses, join multiple tables, and use DECODE to count pets by species. The last four steps build a faculty and bonus tracking scenario, where MERGE updates existing mentor bonuses and adds new mentors in one statement.

## Skills Learned
- Writing single-row subqueries in a WHERE clause to compare a value with an average
- Using a subquery in a FROM clause to summarize rows before joining them
- Filtering grouped results with a subquery in a HAVING clause
- Combining several tables and subqueries to find the latest record
- Counting values by category with DECODE inside a grouped query
- Updating and inserting rows in one step with MERGE

## Tools Used
- Oracle Live SQL, named in the assignment (my screenshots were taken in Oracle FreeSQL at freesql.com)
- Microsoft Word, used to collect the screenshots and solutions
- A generative AI tool, used for examples and troubleshooting

## Steps

### Part 1: Single-Row Subquery in a WHERE Clause
This query lists each service whose price is higher than the average service price. The inner query calculates the average once, and the outer query compares each service against it. The results show two services above the average.

![Ref 2: Query selecting services whose price is greater than the average service price, showing FULL BATH and HAIRCUT.](images/ref2.png)
*Ref 2: Query selecting services whose price is greater than the average service price, showing FULL BATH and HAIRCUT.*

![Ref 3: Sysdate check with my name.](images/ref3.png)
*Ref 3: Sysdate check with my name.*

### Part 2: Multiple-Column Subquery in a FROM Clause
This query builds a summary of each customer's appointment count and most recent appointment date in a subquery. It then joins that summary back to the CUSTOMER table on the customer ID. Each customer appears once, with the count and the last appointment date.

![Ref 4: Query using a FROM subquery that counts appointments and finds the last appointment date for each customer, joined to CUSTOMER.](images/ref4.png)
*Ref 4: Query using a FROM subquery that counts appointments and finds the last appointment date for each customer, joined to CUSTOMER.*

![Ref 5: Sysdate check with my name.](images/ref5.png)
*Ref 5: Sysdate check with my name.*

### Part 3: Subquery with GROUP BY and HAVING
This query groups appointments by groomer and counts them. The HAVING clause keeps only groomers whose appointment count is above the average count per groomer. The results show one groomer, NAIR, with two appointments.

![Ref 6: Query grouping appointments by groomer, with HAVING keeping groomers whose appointment count is above the average, showing NAIR with two appointments.](images/ref6.png)
*Ref 6: Query grouping appointments by groomer, with HAVING keeping groomers whose appointment count is above the average, showing NAIR with two appointments.*

![Ref 7: Sysdate check with my name.](images/ref7.png)
*Ref 7: Sysdate check with my name.*

### Part 4: Multiple-Row Subqueries in WHERE and HAVING
This query finds the customers whose total service charges are greater than the total for every customer served by one groomer, Julia Mendez, whose groomer ID is 501. The inner query in the HAVING clause returns one total for each customer that groomer served, and the > ALL comparison requires the customer total to beat every one of them. The result shows one customer, Lena Park.

![Ref 8: Query using a WHERE subquery with IN and a HAVING subquery with greater than ALL, showing customer Lena Park.](images/ref8.png)
*Ref 8: Query using a WHERE subquery with IN and a HAVING subquery with greater than ALL, showing customer Lena Park.*

![Ref 9: Sysdate check with my name.](images/ref9.png)
*Ref 9: Sysdate check with my name.*

### Part 5: Three-Table Join with a Subquery
This query joins CUSTOMER, PET, and APPOINTMENT. The WHERE subquery finds the latest appointment date in the whole APPOINTMENT table. The result shows the customer, the pet, the species, and the appointment date for the most recent appointment.

![Ref 10: Query joining CUSTOMER, PET, and APPOINTMENT, with a subquery that returns the most recent appointment date, showing Lena Park and her dog Buddy.](images/ref10.png)
*Ref 10: Query joining CUSTOMER, PET, and APPOINTMENT, with a subquery that returns the most recent appointment date, showing Lena Park and her dog Buddy.*

![Ref 11: Sysdate check with my name.](images/ref11.png)
*Ref 11: Sysdate check with my name.*

### Part 6: DECODE in a Multi-Table Query
This query joins APPOINTMENT, PET, and GROOMER. It uses DECODE twice to count dog appointments and cat appointments separately for each groomer, returning 1 for a match and 0 otherwise, then sums those values. The results show each groomer's dog and cat counts.

![Ref 12: Query using two DECODE functions inside SUM to count dog and cat appointments for each groomer.](images/ref12.png)
*Ref 12: Query using two DECODE functions inside SUM to count dog and cat appointments for each groomer.*

![Ref 13: Sysdate check with my name.](images/ref13.png)
*Ref 13: Sysdate check with my name.*

### Part 7: Creating the Faculty Table
For the mentoring scenario, I created the FACULTY table and inserted four professors. In this data, the F_SUPER column holds the ID of each professor's mentor.

![Ref 14: Script creating the FACULTY table and inserting four faculty rows.](images/ref14.png)
*Ref 14: Script creating the FACULTY table and inserting four faculty rows.*

![Ref 15: Sysdate check with my name.](images/ref15.png)
*Ref 15: Sysdate check with my name.*

### Part 8: Creating the Bonus Table with a Subquery
I created the BONUS table with an F_ID primary key and a BONUS column that defaults to 1000. Then I used INSERT with a subquery to copy each distinct mentor ID from FACULTY into BONUS. The result has one row, for mentor 4, with a bonus of 1000.

![Ref 16: Script creating the BONUS table with a default bonus of 1000, copying mentor IDs with a subquery, and showing the result.](images/ref16.png)
*Ref 16: Script creating the BONUS table with a default bonus of 1000, copying mentor IDs with a subquery, and showing the result.*

![Ref 17: Script output from the bonus table setup, including the earlier faculty table reset.](images/ref17.png)
*Ref 17: Script output from the bonus table setup, including the earlier faculty table reset.*

### Part 9: Adding New Faculty
I added two new faculty members. James Sealy reports to Teresa Marx, which makes Marx a mentor. John Smith has no mentor. The table now shows six faculty rows.

![Ref 18: Script inserting faculty IDs 5 and 6 and selecting all faculty rows.](images/ref18.png)
*Ref 18: Script inserting faculty IDs 5 and 6 and selecting all faculty rows.*

![Ref 19: Script output showing the two new faculty inserts, with a sysdate check.](images/ref19.png)
*Ref 19: Script output showing the two new faculty inserts, with a sysdate check.*

### Part 10: MERGE to Update and Add Mentors
The MERGE statement compares the BONUS table with the distinct mentor IDs in FACULTY. When a mentor is already in BONUS, it raises that bonus by 1 percent. When a mentor is not yet in BONUS, it inserts that mentor with the default bonus. Mentor 4 moved from 1000 to 1010, and newly added mentor 1 was inserted at 1000.

![Ref 20: MERGE statement updating existing mentor bonuses by 1 percent and inserting new mentors, followed by a select showing mentor 4 at 1010 and mentor 1 at 1000.](images/ref20.png)
*Ref 20: MERGE statement updating existing mentor bonuses by 1 percent and inserting new mentors, followed by a select showing mentor 4 at 1010 and mentor 1 at 1000.*

![Ref 21: Sysdate check with my name.](images/ref21.png)
*Ref 21: Sysdate check with my name.*

### Part 11: ERD from the Previous Assignment
This is the ERD from the earlier assignment. It shows the CUSTOMER, PET, CAT, DOG, APPOINTMENT, APPOINTMENT_SERVICE, SERVICE, and GROOMER tables that the queries in this project use.

![Ref 1: ERD from the M2.2 assignment showing customers, pets, appointments, services, and groomers.](images/ref1.png)
*Ref 1: ERD from the M2.2 assignment showing customers, pets, appointments, services, and groomers.*

### Part 12: Reflection on Using AI
I used AI in two separate chats, one for references and examples and one for troubleshooting. It was most useful when I was stuck, because examples and references showed me where to start and helped me learn the concept. It was less helpful when it did not know my table and column names, since it guessed and confused me more. I did not copy any guessed answer. I checked each query against my own schema and the class examples, and I trusted a query only after it ran on my tables. I rejected queries that used made-up names, were more complicated than the problem needed, or used logic I could not explain. Next time I will give the AI my actual schema before asking for SQL, which would have prevented most of the guessing.
