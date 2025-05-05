This page provides a high-level overview of the technical architecture behind the QR Restaurant System, covering backend, frontend, infrastructure, and communication layers.

---

#### **Frontend**

The frontend is built using **React** with **Vite** as the modern, fast build tool. It serves two user interfaces:
- A **mobile-first guest interface**, accessed via QR code scanning without the need to log in.
- A **desktop-optimized staff dashboard**, used by waiters and managers to monitor table status, manage orders, and receive notifications in real time.

This separation allows the application to cater to both casual, anonymous users and authenticated staff with richer access.

---

#### **Backend**

The backend is developed in **ASP.NET Core (.NET 9)**, exposing a set of **RESTful APIs**. 
It handles core business logic including:
- Table state changes and QR validation
- Order submission and approval
- Session management for both guests and staff
- Role-based access control using **JWT tokens**

![image](https://github.com/user-attachments/assets/c9869358-bb29-4747-bfb2-9c10e4117cb1)


##### Controllers
The API is stateless and well-structured for potential expansion into a microservices architecture.
Controllers are minimal and only receive requests and forward them to dedicated services for further processing.
Each Controller and its endpoints have proper  `[Authorize]` attributes that instantly reject resources with insufficient roles and permissions.
Controllers are based mostly on database entities, with addition of:
- notifications (table based, stored in redis)
- auth (login / logout)

#### Services
Each entity has its own service - orders, tables, places, etc. with addition of support tables such as:
- guest sessions and group sessions (for binding "anonymous" guests to tables in real time)
- validation service (business and cross entity concerns):
	- does author have access to data from this entity? (place, orders, tables)
	- does author have sufficient permissions for entity? (admin, regular, guest)
	- existence of parent entity (business, place, table)
- authorization and jwt service (handles roles and tokens)
- notification service (communication with redis)

Services map given models from database into appropriate DTOs for controllers via Automapper tool, though it will be done manually in the future.

All requests that fail validation or business checks throw self-explanatory exception that is forwarded to exception handling middlewares that handle client messages and appropriate logging.

#### Repositories
Each database entity has a corresponding model with navigation properties configured.
Annotation is done with attributes from which EF creates database schema.
There is a Generic repository that implements basic features, such as add, delete, update and getall.
Custom reads and joins is encouraged to be done with custom repositories that inherit from main one.

---

#### **Database**

The application uses **PostgreSQL** as the primary data store. It's accessed through **Entity Framework Core (EF Core)**, enabling strong typing and LINQ-based querying in the service layer. The schema includes models like `Tables`, `Orders`, `Staff`, `Guests`, and more, designed to reflect real-world relationships in the restaurant domain.


![Untitled](https://github.com/user-attachments/assets/97a20d24-1e73-4197-8601-8edca0576ad6)

---

#### **Cache & Realtime Communication**

**Redis** is used as a lightweight in-memory cache and pub/sub mechanism. 
It plays a central role in:
- Managing pending table notifications (e.g. "Call waiter")
- Enabling real-time staff alerts via **SignalR**, so staff instantly receive guest requests without polling

Redis makes the system responsive and scalable while offloading short-lived data from the primary database.

---

#### **CI/CD**

The project uses **GitHub Actions** to automate continuous integration and deployment tasks:

- Build validation and test execution on every commit
- Docker image builds and push to container registry
- Linting, SonarCloud analysis, and smoke tests

This pipeline ensures that every code change is tested, reviewable, and deployable with minimal friction.

---

#### **Deployment**

Local Deployment is handled using **Docker Compose**, which orchestrates the frontend, backend, PostgreSQL, and Redis services. This setup:

- Supports both local development and production deployment
- Ensures consistency across environments
- Makes onboarding new developers simple by providing a reproducible infrastructure

In Production, we use dedicated GitHub action that applies migrations to database and deploys both frontend and backend containers from repository to Azure container services.

----

#### Additional tools and resources
- Figma: https://www.figma.com/design/9skQgT6qOISLZYrR51RInZ/Coffee?node-id=63-169&p=f&t=Km4OHyCgoWnb1KUA-0

![image](https://github.com/user-attachments/assets/22ed49fa-c75e-42fd-88fc-6db190f706b3)

- SonarCloud: https://sonarcloud.io/project/overview?id=mdabcevic_mk2

![image](https://github.com/user-attachments/assets/7fa5ee42-c88b-4114-b86c-95433f8810ec)

