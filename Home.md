# Welcome to the SQL wiki!
**3 main uses of SQL**
1. Update data
2. Write Data
3. Read Data

* Primary Key is not Nullable

#### `SELECT`
```
SELECT <column> FROM <table>
SELECT * FROM <table>`
SELECT * FROM <table> LIMIT <number>
```

#### `IN`
`SELECT ProductID, UnitPrice, SupplierID FROM Products WHERE SupplierID IN (9, 10, 11);`
* Executes faster than `OR`
* Order doesn't matter with `IN`
* Can contain another `SELECT`

#### `OR`
```SELECT ProductName, UnitPrice, SupplierID
FROM Products 
WHERE ProductName = 'Tofu' OR 'Konbu';
```
```SELECT ProductName, UnitPrice, SupplierID 
FROM Products 
WHERE ProductName = 'Tofu' OR 'Konbu' AND UnitPrice > 15;
```
* Can be used with `AND`
* `AND` is processed before `OR`
* Use () to control order

#### `ORDER BY`
* Takes one or more column names
* Add comma after each column name
* Can sort by a column not retrieved
* Must always be last clause of `SELECT` statement

#### `AS`
`SELECT ProductID, UnitPrice * UnitsOnOrder AS Total_Order_Cost FROM Products`
* Creates new column

#### Aggregate Functions
```
SELECT COUNT (CustomerID) AS total_customers FROM Customers
SELECT MAX(UnitPrice) AS max_prod_price FROM Products
```
**Using DISTINCT on aggregate functions** 

`SELECT COUNT(DISTINCT CustomerID) FROM Customers`

CanNOT use DISTINCT on COUNT(*)

#### Wildcards `%`
`%Pizza` Grabs anything ending with word pizza

`Pizza%` Grabs anything after the word pizza

`%Pizza%` Grabs anything before and after the word pizza

`t%@gmail.com` Grabs anything that starts with t and ends with @gmail.com

* Can only be used with strings
* Cannot be used for non-text datatypes
* Search pattern made from literal text
* Uses `LIKE` as an operator(technically a predicate)
* Will not match NULLS

#### `GROUP BY`
`SELECT customerID, COUNT (*) AS orders FROM GROUP BY CustomerID HAVING COUNT (*) >= 2;`
* WHERE filters before data is grouped
* HAVING filters after data is grouped
* Rows eliminated by WHERE will not be included in the group
* Does not sort groups
#### Order of Occurence
![](https://learnsql.com/blog/sql-order-of-operations/1.png)

#### Joins
![](https://4.bp.blogspot.com/-_HsHikmChBI/VmQGJjLKgyI/AAAAAAAAEPw/JaLnV0bsbEo/s1600/sql%2Bjoins%2Bguide%2Band%2Bsyntax.jpg)
##### Self Join 
```
SELECT a.column_name, b.column_name...
FROM table1 a, table1 b
WHERE a.common_field = b.common_field;
```

#### Case Statements



#### Snowflake vs. Star Schemas
Snowflake Schema
> * In data warehouses. As the warehouse is Data Central for the company, we could save lot of space this way.
> * When dimension tables require a significant amount of storage space. In most cases, the fact tables will be the ones that take most of the space

Star Schema

> * In data marts. Data marts are subsets of data taken out of the central data warehouse. They are usually created for different departments and don’t even contain all the history data. In this setting, saving storage space is not a priority.

## SQL Cheat Sheet
![](https://cdn.sqltutorial.org/wp-content/uploads/2016/04/SQL-Cheet-Sheet-1.png)
![](https://cdn.sqltutorial.org/wp-content/uploads/2016/04/SQL-Cheat-Sheet-2.png)
![](https://cdn.sqltutorial.org/wp-content/uploads/2016/04/SQL-Cheat-Sheet-3.png)
## Data Modeling Cheat Sheet
![](http://www.agiledata.org/images/dm101NotationSummary.gif)