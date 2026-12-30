# fuzzy-examples

For the companion-example design boundary, see [docs/design/](docs/design/README.md).

Some of the examples out of the [*Fuzzy Data Matching with SQL*](https://www.oreilly.com/library/view/fuzzy-data-matching/9781098152260/) book from O'Reilly Media.

The [setup scripts](Setup/Readme.md) create schemas, tables and views and load the book data.
They target SQL Server and use `USE [TestDB]`, `GO` batch separators and `IDENTITY` columns.
Review the `DROP` statements before running the scripts in a disposable database.
For another database engine, adapt the scripts to its SQL dialect first.

## Acknowledgement

Some ideas here were taken from [Ponytail](https://github.com/DietrichGebert/ponytail) with great gratitude.
