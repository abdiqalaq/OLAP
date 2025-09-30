# OLAP  – README

Author: Abdiqalaq Issack -243

----------------------------------------------------

Project Overview
This project demonstrates OLAP (Online Analytical Processing) using Python, SQLite, pandas, and visualization libraries.  
OLAP is central to data warehousing and business intelligence. It allows exploration of data across multiple dimensions, with operations such as slice, dice, drill down, and roll up.

The project includes:
- ROLAP (Relational OLAP)
- MOLAP (Multidimensional OLAP)
- HOLAP (Hybrid OLAP)
- Examples of slice, dice, drill down, and roll up
- Visualizations for better understanding

----------------------------------------------------

What is OLAP?
OLAP (Online Analytical Processing) was popularized in the 1990s by E.F. Codd.  
Unlike OLTP (transaction systems), OLAP is designed for analysis and decision support.

- OLTP: optimized for frequent updates and inserts (e.g., bank transactions).  
- OLAP: optimized for complex queries and aggregations (e.g., average sales by region).

OLAP typically uses cubes with:
- Dimensions (time, product, location, etc.)
- Measures (numeric values such as sales, salary, profit)

----------------------------------------------------

Dataset
We use a small dataset of employees and departments.

Employees:
emp_id | name     | age | salary  | dept_id
1      | Alice    | 30  | 70000   | 1
2      | Bob      | 35  | 80000   | 2
3      | Charlie  | 40  | 120000  | 1
4      | David    | 28  | 60000   | 3
5      | Eva      | 32  | 75000   | 2
6      | Frank    | 45  | 90000   | 1

Departments:
dept_id | dept_name
1       | HR
2       | Engineering
3       | Sales

This dataset is small but sufficient to show OLAP operations.

----------------------------------------------------

How to Run
1. Clone the repository.  
2. Ensure you have Python 3 installed.  
3. Install dependencies:  
   pip install pandas numpy seaborn matplotlib  
4. Run the script:  
   python olap_demo.py  
5. The script will:  
   - Create a SQLite database (olap_demo.db)  
   - Load employee and department data  
   - Perform ROLAP, MOLAP, HOLAP operations  
   - Print results to the console  
   - Show visualizations in popup windows  

----------------------------------------------------

ROLAP (Relational OLAP)
ROLAP stores data in relational databases and queries it with SQL.

Example query:
SELECT d.dept_name, AVG(e.salary) AS avg_salary
FROM employees e
JOIN departments d ON e.dept_id = d.dept_id
GROUP BY d.dept_name;

Result:
Engineering  77500
HR           93333
Sales        60000

Advantages: scalable, uses SQL.  
Disadvantages: slower for complex multidimensional queries.

----------------------------------------------------

MOLAP (Multidimensional OLAP)
MOLAP creates in-memory cubes for analysis. In pandas, this is done with pivot tables.

Example pivot:
age         28     30     32     35     40     45
dept_name
Engineering   0     0   75000  80000     0     0
HR            0  70000     0      0 120000 90000
Sales     60000     0     0      0     0     0

Advantages: fast queries once the cube is built.  
Disadvantages: limited by memory, costly to update.

----------------------------------------------------

HOLAP (Hybrid OLAP)
HOLAP combines both relational and multidimensional storage.  
- SQL queries fetch details.  
- Aggregations are performed in memory.

This balances scalability and speed.

----------------------------------------------------

OLAP Operations with Examples
- Slice: Fix one dimension.  
  Example: show only "HR" department → Alice, Charlie, Frank.  

- Dice: Filter on multiple dimensions.  
  Example: HR employees with salary > 60000 → Alice (70k), Charlie (120k), Frank (90k).  

- Drill Down: Move from summary to detail.  
  Example: Start with average salary by department, then break down by employee.  

- Roll Up: Aggregate detail to summary.  
  Example: Total salary by department: HR = 280000, Engineering = 155000, Sales = 60000.  

----------------------------------------------------

Comparison Table
Feature       | ROLAP             | MOLAP              | HOLAP         
--------------|------------------|-------------------|---------------
Storage       | Relational DB     | Multidimensional   | Hybrid        
Query Speed   | Medium            | Very fast          | Medium-Fast   
Scalability   | Very high         | Limited by memory  | High          
Flexibility   | High (SQL)        | Medium             | High          
Updates       | Easy              | Costly             | Medium        

----------------------------------------------------

Visualizations
The project generates:
- Bar charts (average salary by department)  
- Heatmaps (salary by age and department)  
- Drill-down charts (employee-level detail)  
- Roll-up charts (department summaries)

These make OLAP operations easier to understand by providing a graphical perspective.

----------------------------------------------------

Applications
- Retail: sales by product, region, and time.  
- HR: salary analysis across departments.  
- Finance: profit/loss by business unit.  
- Healthcare: patient counts by age, hospital, and diagnosis.  
- Education: student performance across subjects, grades, and regions.  

----------------------------------------------------

Conclusion
OLAP enables multidimensional analysis of data.  
- ROLAP works well for very large datasets stored in relational databases.  
- MOLAP is faster for repeated queries but limited by memory.  
- HOLAP combines strengths of both approaches, often used in enterprise BI systems.  

With slice, dice, drill down, and roll up, analysts can flexibly move between detail and summary.  
This demo uses a toy dataset, but the same techniques scale to millions of records.  

Overall, OLAP is a cornerstone of business intelligence, supporting decisions in retail, finance, HR, healthcare, and beyond.  

----------------------------------------------------
