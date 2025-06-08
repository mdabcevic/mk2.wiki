This page is dedicated to listing and explaining commonly used tools during lifecycle of this solution.

## Docker
Docker was used to instantiate and use different components within this solution, Postgres and Redis being most important ones, but also to locally test frontend and backend images before requesting a Merge Review.

![image](https://github.com/user-attachments/assets/59419528-e6f6-4266-b2e1-41ac12c694d6)

## Figma
Figma was extensively used for designing the UI/UX layout of our solution.
Content:
* Final Version: page for all currently deployed designs for screens within the solution.
* Colors: List of used and potentially usable colors in the future.
* Components: Variations of smaller components used in final pages.
* Old: Previous, dark mode version that was deprecated.
* Guest prototype flow:
* Management prototype flow:
* Resources: https://www.figma.com/design/9skQgT6qOISLZYrR51RInZ/Coffee?node-id=63-169&p=f&t=Km4OHyCgoWnb1KUA-0

## SonarCloud
SAST cloud tool used to track quality of code, test coverage and many other helpful dashboards for easy maintain of code.
During development, it was mostly used to improve backend code quality, as well as fix security threats and potential bugs.

As of 08/06/2025, this is the current state of the analysis:

"Production" overview

![image](https://github.com/user-attachments/assets/f63cc3ce-6959-44bc-ada7-f9f484d4927a)

![image](https://github.com/user-attachments/assets/ae1040fe-065f-4392-b182-658d1469f91a)

![image](https://github.com/user-attachments/assets/458c18dc-85b8-49a8-94b6-10960b68c0c1)

Test coverage

![image](https://github.com/user-attachments/assets/48ef9d02-c699-44ca-b5d9-196b2dd42664)

URL to resource: https://sonarcloud.io/project/overview?id=mdabcevic_mk2

## Miro

Alternative to draw.io for creating diagrams and visualize progress.
Currently set to private.

## Dbdiagram.io

Used for creating postgres database schemas.
Currently set to private, but current database schema is available here.

![Untitled (1)](https://github.com/user-attachments/assets/0b5bea30-b19b-4f14-baa0-b4f24214d984)

## EF Migrations

Global VS Tool used for automatically creating database snapshots and migrations based on C# models.

As this project utilizes code-first approach, models are created in Bartender.Data project.

Columns are listed and described with common attributes in models whenever possible - when not, AppDbContext is used to create advanced rules.
Whenever change is made, appropriate migration file needs to be created with `dotnet ef migrations add SetupComplete --project Bartender.Data --startup-project BartenderBackend`.

After merging the code, use `dotnet ef database update --project Bartender.Data --startup-project BartenderBackend` command to ensure your local database is up to date.

Migrations to production database are applied in similar manner but via GitHub Actions CI/CD pipeline.

## OWASP ZAP
DAST tool used in GitHub Actions CI/CD pipeline that performs a spiderweb crawl over the exposed API in attempt to find vulnerabilities.

## Scalar UI
Alternative to SwaggerUI for auto-documenting API as well as testing it locally.

https://github.com/user-attachments/assets/cfda0d12-c6de-4af5-a6b4-fa557ec9e5d1

## PgAdmin
Interface for communicating with different Postgres instances and executing SQL queries over them.

![image](https://github.com/user-attachments/assets/7bc71917-4baf-4558-af8b-5a8ac528a598)


