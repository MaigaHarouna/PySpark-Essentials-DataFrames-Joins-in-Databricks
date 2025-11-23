Spark DataFrame & Join Operations – Notebook Summary

This notebook provides a practical introduction to working with PySpark DataFrames in Azure Databricks.
It covers schema definition, data ingestion, filtering operations, and several types of joins commonly used in data engineering workflows.

🏗️ 1. Creating a DataFrame

The notebook begins by defining an explicit schema using StructType and StructField:

from pyspark.sql.types import StructType, StructField, StringType, IntegerType


Data is structured as a list of dictionaries representing employee records:

emplID

Name

Salary

Departement

doj (Date of Joining)

Gender

The DataFrame is created using:

employees_df = spark.createDataFrame(new_employees, schema=employee_schema)

🔎 2. Filtering Data

The Filters section shows how to:

Apply simple or complex filter conditions

Chain multiple logical operators (&, |)

Select subsets of columns

Example:

employees_df.filter(employees_df.Salary > 50000)

🔗 3. Join Operations

A major part of the notebook covers Spark DataFrame joins, demonstrating how to merge datasets based on matching keys.

✔️ Inner Join

Returns only rows that match in both DataFrames.

employees_df.join(departments_df, employees_df.Departement == departments_df.department, "inner")

✔️ Left Join

Returns all rows from the left DataFrame and matching rows from the right DataFrame.

employees_df.join(departments_df, employees_df.Departement == departments_df.department, "left")

✔️ Left Anti Join

Returns rows from the left DataFrame that have no match in the right DataFrame.

employees_df.join(departments_df, employees_df.Departement == departments_df.department, "leftAnti")

🎯 Learning Objectives

By working through this notebook, you learn to:

Define PySpark DataFrame schemas

Create DataFrames from Python structures

Apply filtering and transformation logic

Perform essential join operations

Work effectively within Azure Databricks notebooks

🧠 Skills Demonstrated

PySpark Schema Definition

DataFrame Creation

Data Filtering & Transformations

Join Operations (Inner, Left, Left Anti)

Databricks Notebook Development
