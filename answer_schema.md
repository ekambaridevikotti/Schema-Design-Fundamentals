# Schema Design Fundamentals -- Relational Databases

## What is Schema Design and What a Database Schema Represents

Schema design is the process of planning how data will be structured,
stored, and related in a relational database. A database schema
represents the blueprint of the database, defining tables, columns, data
types, relationships, constraints, and rules that organize how data is
stored and accessed.

## Why Schema Design is Required Before Writing Backend Code

Schema design must be completed before backend development because it
determines how data is stored, retrieved, and validated. A strong schema
reduces future errors, prevents rework, and ensures backend logic works
efficiently with the database.

## Impact of Poor Schema Design

Poor schema design leads to duplicate data, inconsistent records, slow
performance, and difficulty in scaling applications. It also increases
maintenance complexity and the risk of data corruption.

## Validations in Schema Design and Why Databases Enforce Them

Validations protect data integrity by enforcing rules such as: - NOT
NULL: Prevents missing values - UNIQUE: Avoids duplicate entries -
DEFAULT: Assigns automatic values - PRIMARY KEY: Ensures unique row
identification

Databases enforce these rules to keep stored data accurate, reliable,
and consistent.

## Difference Between a Database Schema and a Database Table

A database schema is the complete structural plan of a database,
including tables and constraints. A database table is a single structure
within the schema that stores records for a specific entity.

## Why a Table Should Represent Only One Entity

Each table should store data for only one entity to maintain clarity,
reduce redundancy, and follow normalization principles. This makes data
easier to manage and update.

## Why Redundant or Derived Data Should Be Avoided

Storing repeated or derived data wastes storage space and increases the
risk of inconsistencies. Such data should be calculated dynamically to
ensure accuracy.

## Importance of Choosing Correct Data Types

Choosing appropriate data types improves performance, ensures valid data
entry, saves storage, and allows accurate operations such as
calculations and comparisons.

## Conclusion

Effective schema design improves data quality, scalability, system
performance, and long-term maintainability in relational database
systems.
