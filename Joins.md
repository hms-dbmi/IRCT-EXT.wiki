# Joins

## Introduction
Provides a set of different joins that can be used to combine two result sets together.

## Installation
1. Download the latest version of the Joins.sql script which can be found [here](https://github.com/hms-dbmi/IRCT-EXT/blob/master/src/main/resources/Joins.sql).
2. Run the sql script against the IRCT DB.
3. Restart the IRCT

## Join Types

| Name | Path | Description |
|------|------|-------------|
| Left Outer Join | leftOuterJoin | Performs a left outer join on two result sets |
| Right Outer Join | rightOuterJoin | Performs a right outer join on two result sets |
| Full Outer Join | fullOuterJoin | Performs a full outer join on two result sets |
| Inner Join | innerJoin | Performs an inner join on two result sets |
| Union Join | unionJoin | Performs an union join on two result sets |


## Fields

| Name | Path | Description | Required | Types | Supported Values |
|------|------|-------------|----------|-------|------------------|
| Left Result Set | LeftResultSet | Left Result Set | True | RESULTSET | NA |
| Left Column | LeftColumn | Left Column | True | COLUMN | NA |
| Right Result Set | LeftResultSet | Left Result Set | True | RESULTSET | NA |
| Right Column | RightColumn | Right Column | True | COLUMN | NA |
