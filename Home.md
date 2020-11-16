# Welcome to the SQL wiki!
**3 main uses of SQL**
1. Update data
2. Write Data
3. Read Data

* Primary Key is not Nullable

#### `SELECT`
`SELECT <column> FROM <table>`

`SELECT * FROM <table>`

`SELECT * FROM <table> LIMIT <number>`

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