# SQL database project with Azure Pipelines

A SQL Server Database Project (`002-Database.sqlproj`, targeting Azure SQL Database) with two table definitions, `Product` and `Table1`, plus an Azure Pipelines build. It was an exercise in putting a database schema under source control and building it in CI as a first step towards database CI/CD in the cloud.

## Contents

- `002-Database.sqlproj` / `002-Database.sln`: the database project (builds a `.dacpac`)
- `Product.sql`, `Table1.sql`: table definitions
- `azure-pipelines.yml`: on pushes to `main`, restores, builds the solution with VSBuild on a Windows agent and runs VSTest

## Building it

Open `002-Database.sln` in Visual Studio with SQL Server Data Tools and build, or run the pipeline in Azure DevOps. The resulting `.dacpac` can be published to an Azure SQL database with Visual Studio or `SqlPackage`.
