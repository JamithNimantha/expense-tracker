# Expense tracker

A small Spring Boot web app for logging income and expenses by category, with a running balance per user.

The package name (`lk.ac.iit.asd.grp15`) comes from its start as group coursework at university.

## What it does

- Lets people register and log in. Passwords are hashed with BCrypt.
- Records transactions as income or expense, each with a description, amount, date and category.
- Lists a user's transactions, newest first, with the total (income minus expenses) underneath.
- Filters the list to income only or expenses only, and searches by description.
- Lets you edit and delete transactions.
- Manages categories (add, edit, delete). Each new user gets a copy of the default categories: Food, Transport, Entertainment and Salary.
- Keeps each user's data separate by filtering on the `createdBy` audit field.

## Tech

Spring Boot 3.2.2, Java 17, Spring MVC, Spring Security, Spring Data JPA, Thymeleaf with the layout dialect, H2, Lombok. The pages use Bootstrap 4 and jQuery from public CDNs.

## Run it

You need Java 17 or newer. Maven is not required because the repo includes the Maven wrapper (Maven 3.9.5).

```bash
git clone https://github.com/JamithNimantha/expense-tracker.git
cd expense-tracker
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

Then open http://localhost:8080 and register an account. No external database or service is needed. Without internet access the pages load but have no styling, because CSS and JavaScript come from CDNs.

To build a jar and run the single test (a Spring context load test):

```bash
./mvnw package
java -jar target/expense-tracker-1.0.jar
```

## Configuration

Everything is in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:h2:file:./data/expense_tracker
spring.datasource.username=<db-user>
spring.datasource.password=<db-password>
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
spring.jpa.hibernate.ddl-auto=update
server.address=0.0.0.0
server.port=8080
```

- The database is a file under `./data/`, relative to where you start the app. Switch to the commented-out `jdbc:h2:mem:expense_tracker` line for a throwaway in-memory database.
- Hibernate creates and updates the tables on start (`ddl-auto=update`).
- `server.address=0.0.0.0` makes the app reachable from other machines on your network. Change it to `127.0.0.1` if you don't want that.

## How it works

- `TransactionController`, `CategoryController` and `UserController` serve Thymeleaf pages under `src/main/resources/templates`.
- JPA auditing (`AuditConfig`, `AuditorAwareImpl`) fills in `createdBy` and `modifiedBy` from the logged-in user. Queries use `createdBy` to show only your own records.
- `Transaction.getAmount()` returns expenses as negative numbers, so the total is a plain sum.
- The income and expense filter uses a singleton `FilterFactory` that returns an `ICriteria` implementation (`Income` or `Expense`).
- `DataInitializer` seeds an `admin` user and the default categories on first start. The admin password is hard-coded in that class, so change it before running this anywhere shared.

## Known limitations

- Delete actions need a check that the record belongs to the signed-in user before this is used for real data.
- The registration page does not show validation errors. If a username is under 6 characters, already taken, or the password is not 8 to 32 characters, the form just reloads.
- An unknown `?filter=` value causes a server error.
- The "recurring" option is stored but nothing acts on it. There are no recurring transactions or reports.
- The H2 console path is open in the security config, but Spring Security's default CSRF and frame protection may stop the console from working without extra setup.
- Only one test exists, and it only checks that the application context starts.
