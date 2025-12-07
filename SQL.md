## General Notes ✨

- **SQL** (**S**tructured **Q**uery **L**anguage): is Used to Manage and Manipulate Relational Databases.

- **SQL Keywords** are **NOT Case Sensitive**: `select` is the Same as `SELECT`.

- Always End SQL Statements with a Semicolon (`;`). ⚡

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### Comments 📝

- **Single-Line Comments**: Start with `--`.

- **Multi-Line Comments**: Start with `/*` and End with `*/`.

<br>

## --cRud-- (DML) 🧪

### `SELECT` & `FROM` 🎯

```SQL
SELECT DISTINCT @Cols
FROM Table_Name;
```

- `DISTINCT`: Eliminates **Duplicate** Values.

**@Cols** Could Be:

1. `*` → All Columns/Attributes.

2. `Attribute1, Attribute2, ...etc.`

3. `Table1.Attribute1, Table2.Attribute2` → Used When **Combining Tables**.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### `AS` (Alias) 🪄

- Used to Rename Columns or Tables to Simplify Queries and Make them Shorter, Especially When **Joining Two Tables**.

  ```sql
  SELECT CustomerID AS ID, CustomerName AS Customer
  FROM Customers;
  ```

- Used to Combine **Multiple Attributes**.

- [Read More about `AS`](https://www.w3schools.com/SQL/SQL_ref_as.asp)

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### Joining Tables 🔗

```SQL
INNER JOIN Table2 ON
Table1.StudentID = Table2.StudentID;
```

**TIP** 💡 : Prefix `Table_Name` with `Attribute_Name` in the `SELECT` Statement to Avoid Errors When an Attribute is Found in Multiple Tables. (e.g. `Table_Name.Attribute_Name`)

**Types of Joins** 🧩:

I. **INNER JOIN (Default)**: Returns Records with Matching Value(s) in **BOTH Tables**.

II. **LEFT JOIN**: Returns ALL Records from the **Left Table** (Table1), and Matching Records from the **Right Table** (Table2). Rows Without Matches from the Right Table are Filled with **NULL**.

III. **RIGHT JOIN**: Returns ALL Records from the **Right Table** (Table2), and Matching Records from the **Left Table**. Rows Without Matches from the Left Table are Filled with **NULL**.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### Filtering With `WHERE` 🔍

Used to **Filter Rows** Based on Conditions.

**NOTE**: Text Values Should Be Wrapped in **Single Quotes** (`' '`).

<br>

#### Comparison Operators 🧮

1. **`=`**: Equal Operator.

2. **`>`, `<`, `>=`, `<=`, `!>`, `!<`**: Comparison Operators.

3. **`<>`**: **Not Equal** (Equivalent to **`!=`**).

4. **`BETWEEN`**: Defines a Range (Inclusive).

```SQL
SELECT *
FROM Products
WHERE Price BETWEEN 50 AND 100;
```

**`BETWEEN`** 💡 Includes Both the **Start** and **End** Values!

5. **`IN`**: Specifies Multiple Possible Values.

- **TIP**: The **`IN`** Operator Is a Shorthand for Multiple **`OR`** Conditions.

```SQL
SELECT *
FROM Customers
WHERE City IN ('Paris', 'London');
```

6. **`LIKE`**: Searches for a **Pattern**.

- ✅ `%`: Represents **Zero, One, or Multiple Characters**.

  ```SQL
  SELECT *
  FROM Customers
  WHERE CustomerName LIKE 'A%';
  ```

- ✅ `_`: Represents **A Single Character**.

- ✅ `[ ]`: Matches Any **Single Character** Within the Brackets.
  Example: `[aeiou]%` Matches Any Word Starting With a Vowel (`a`, `e`, `i`, `o`, `u`).

  - **Ranges in `[ ]`**: You Can Specify Ranges Using the `-` Operator.

  Example: `[a-z]` Matches Any Single Lowercase Letter.

- ✅ [More Wildcards](https://www.w3schools.com/SQL/SQL_wildcards.asp)

<br>

#### Logical Operators 🧠

- **`AND`**, **`OR`**, & **`NOT`**

**NOTE**: When Combining Multiple Operators, Use **Parentheses** (`()`) to Ensure Correct Precedence.

```SQL
SELECT *
FROM Customers
WHERE
  Country = 'Spain' AND
  (CustomerName LIKE 'G%' OR CustomerName LIKE 'R%');
```

<br>

- `IS NULL` & `IS NOT NULL` Operators ❓

Used to Test for **`NULL`** Values.

- **TIP**: Always Use **`IS NULL`** for Detecting `NULL`.

  ```SQL
  WHERE Attribute IS NULL;
  ```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### Aggregates & Grouping 🧮📊

1. **`COUNT()`**: Returns the **Number of Rows** in the Table.

```SQL
SELECT COUNT(@Col)
FROM Table_Name
WHERE Condition(s);
```

**NOTE**: If You Specify a **`Column_Name`** Instead of `(*)`, NULL Values Will **NOT** Be Counted.

**NOTE**: Can Also Be Used with **`DISTINCT`** To Count the Number of **Unique Values** in a Specific Column.

```SQL
SELECT COUNT(DISTINCT Col_Name)
FROM Table_Name;
```

2. **`SUM()` & `AVG()`**: Compute **Totals** and **Averages**.

   **NOTE**: The Parameter Inside the **`SUM()`/`AVG()`** Functions Can Be a Math Expression.

```SQL
SELECT SUM(Quantity * 10)
FROM OrderDetails;
```

**NOTE**: NULL Values Are **IGNORED**.

3. **`MIN()` & `MAX()`**: Retrieve the **Minimum** and **Maximum** Values.

**NOTE**: The **`AS`** Keyword Can Be Used To Give the Aggregated Column a Name.

```SQL
SELECT COUNT(*)
AS [Number of Records]
FROM Products;
```

<br>

#### `GROUP BY` With Aggregates 📊

[Video Explanation 🎥](https://youtu.be/FztbYXeOEQ4?si=wMyYFHhWgrzjO6qy)

Best Described as: **"Find the Number of Customers in EACH Country"**

**NOTE**: If You Use **`GROUP BY`**, ALL `SELECTED` Attributes **MUST** Either Be in the `GROUP BY` Clause or Used in an Aggregate Function.

**Wrong** ❌:

```SQL
SELECT Name, SUM(Sales)
FROM Employees
GROUP BY Department;
```

**Correct** ✅:

```SQL
SELECT Department, SUM(Sales)
FROM Employees
GROUP BY Department;
```

<br>

#### `WITH ROLLUP`: Adding a Grand Total

- Produces a New Row Showing the **Grand Total** (Sum of Sums) for a Column.

```SQL
SELECT Region, SUM(Sales) AS Total_Sales
FROM Sales_Table
GROUP BY Region
WITH ROLLUP;
```

<br>

#### **`HAVING`** Clause

- **`HAVING`** Is Similar to **`WHERE`**, but It Filters **Aggregate Functions**.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### Sorting and Limits 📊🔢

#### Ordering the Result-Set ⏬

```SQL
ORDER BY Attribute1, Attribute2 ASC|DESC
```

- **`ASC`**: (Default Value) **Ascending Order** ⬇️

- **`DESC`**: **Descending Order**⬆️

**NOTE**: For **String Values** 📝, the **`ORDER BY`** Keyword Will Order Alphabetically.

```SQL
SELECT *
FROM Customers
ORDER BY
  Country ASC,
  CustomerName DESC;
```

Initially, It Orders by **`Country`** 🌍, But If Some Rows Have the Same **`Country`**, It Orders Them by **`CustomerName`** 🧑‍💻.

<br>

#### `LIMIT` Clause 📝

The **`LIMIT`** Clause Is Used to Specify the **Number of Records** 🔢 to Return. It Is Useful on Large Tables with Thousands of Records 📈.

```SQL
SELECT Attribute(s)
FROM Table_Name
LIMIT Number;
```

**NOTE**: The **`LIMIT`** Clause Might Have a Different Keyword Depending on the SQL System You're Using ⚙️.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### Subqueries 🔍

- **Subqueries** Are Queries within a Query.
  [Video Explanation 🎥 ](https://youtu.be/i5acg3Hvu6g?si=pc00EgNU0prAtXkM)

```SQL
SELECT Name
FROM Employees
WHERE DepartmentID IN
(
 SELECT ID
 FROM Departments
 WHERE Name = 'Sales'
);
```

<br>

## --Crud-- (DDL) 🏗️

### `CREATE TABLE`

```SQL
CREATE TABLE Table_Name (
 ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
 Name VARCHAR(255) NOT NULL
);
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### Some Constraints 📝:

- **`NOT NULL`** ❌: Ensures a Column **Cannot** Have NULL Values.

- **`UNIQUE`** 🔑: Ensures All Values in a Column Are **Unique**.

- **`PRIMARY KEY`** 🗝️: Combines **`NOT NULL`** + **`UNIQUE`** to Uniquely Identify a Record.

- **`FOREIGN KEY`** 🔗: Ensures **Referential Integrity** by Preventing Actions (e.g., Inserts, Deletes, Updates) that Would Violate Links Between Related Tables.

- **`AUTO_INCREMENT`** 🔢: Allows a **Unique Number** to be Generated Automatically when a New Record is Inserted into a Table.

  **NOTE**: This Keyword Can Have Different Names Depending on the SQL/DB Version.

- **`CHECK( Condition )`** ✅: Ensures that the Values in a Column Satisfy a Specific Condition.

- **`DEFAULT = Value`** 💡: Sets a Default Value for a Column if No Value is Specified.

<br>

## --crUd-- (DML) 🔧

```SQL
UPDATE Table_Name
SET
  Attribute1 = Value1,
  Attribute2 = Value2, ...etc.
WHERE PrimaryKey = Value;
```

**WARNING**: Missing **`WHERE`** Clause Will Update **ALL** Rows! ⚠️

[Adding New Record(s) into a Table](https://www.w3schools.com/sql/sql_insert.asp)

**NOTE**: You Gotta Put **`NULL`** in **`AUTO_INCREMENT`** Attributes.

<br>

## --cruD-- (DML) 💥

```SQL
DELETE FROM Table_Name
WHERE PrimaryKey = Value;
```

**WARNING**: Missing **`WHERE`** Clause Will Delete **ALL** Rows! ⚠️

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### ⚙️ What to Do When **`Foreign Key`** is Deleted

When a Row in the Parent Table is Deleted, the **Foreign Key Constraint** determines how it affects the Child Table:

- **`ON DELETE SET NULL`**:  
  Sets the Foreign Key in the Child Table to `NULL`. Use this to Preserve the Child Record but Remove the Link to the Parent.

- **`ON DELETE CASCADE`**:  
  Deletes Rows in the Child Table that are Linked to the Deleted Parent Record.

💡 **Where to Define These Actions**:  
Include them while Creating or Modifying the Foreign Key Constraint, like so:

```SQL
FOREIGN KEY (Child_Column)
REFERENCES Parent_Table(Parent_Column)
ON DELETE SET NULL;
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

**NOTE**: To Delete the Tabsle Completely (DDL), Use:

```SQL
DROP TABLE Table_Name;
```
