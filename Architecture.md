This page provides a high-level overview of the technical architecture behind the QR Restaurant System, covering backend, frontend, infrastructure, and communication layers.

![image](https://github.com/user-attachments/assets/8db40134-246d-42dd-b78a-fd0d62499f79)


---

#### **Frontend**

The frontend is built using **React** with **Vite** as the modern, fast build tool. It serves two user interfaces:
- A **mobile-first guest interface**, accessed via QR code scanning without the need to log in.
- A **desktop-optimized staff dashboard**, used by waiters and managers to monitor table status, manage orders, and receive notifications in real time.
- An admin-only view for performance analytics per place, as well as backoffice actions (employee accounts, menu, products, discounts, table layout)

During development, project was structured into public and protected routes.
Common visuals are structures as components for reusability, and additional assets (icons, pictures) are placed into a dedicated folder.
For separating different environments (local, docker testing, production), VITE variables were used.

##### Frontend Dependencies
* **Tailwind**: css stilization of components and screens
* **i18n**: language translations
* **Nivo components**: analytic components (heatmaps, barcharts, line graphs...)
* **qrcode**: generation of QR codes (remark: likely to be enhanced with [QR stilization from here](https://qrcode.antfu.me/#generator).
* **jspdf**: printing QR to PDF.



---

#### **Backend**

The backend is developed in **ASP.NET Core (.NET 9)**, exposing a set of **RESTful APIs**, in addition to SignalR Hub per place. 
It handles core business logic including:
- Table state changes and QR validation
- Order submission and approval
- Session management for both guests and staff
- Role-based access control using **JWT tokens**
- Analytic calculation
- Backoffice management of entities (employees, menu, products, tables...)

##### Backend dependencies
- **ASP.NET Core 9** – Web API Framework used to expose features to the frontend.
- **Entity Framework Core 9** – ORM used for code-first approach of adjusting database, as well as communication with Postgres instances.
- **Npgsql** – PostgreSQL Provider for EF
- **AutoMapper** – DTO/entity mapping (Remark: about to be replaced with hand-written mappings.)
- **BCrypt.Net** – Password hashing
- **JWT + Microsoft.IdentityModel.Tokens** – Authentication (Custom roles and checking process was implemented)
- **SignalR Core** – Real-time commumincations via Hub per each place, mostly for notifications about guest interactions.
- **Redis (via StackExchange.Redis)** – Pub/Sub, caching the notifications per each table in case of retrospective fetching.
- **Serilog + Sinks** – Structured logging to console only for now (Remark: Will be forwarded to ELK stack for detections and alerts)
- **ScalarUI** – alternative to SwaggerUI and Swashbuckle for autodocumenting and testing the endpoints.



##### Controllers
The API is stateless and well-structured for potential expansion into a microservices architecture.
Controllers are minimal and only receive requests and forward them to dedicated services for further processing.
Each Controller and its endpoints have proper  `[Authorize]` attributes that instantly reject resources with insufficient roles and permissions.
Controllers are based mostly on database entities, with addition of:
- notifications (table based, stored in redis)
- auth (login / logout)
- jwt management

In addition, there are custom global middleware that map appropriate codes to service responses based on success or exception.

#### Services
Each data entity has its own service - orders, tables, places, etc. with addition of support tables such as:
- guest sessions and group sessions (for binding "anonymous" guests to tables in real time)
- validation service (business and cross entity concerns):
	- does author have access to data from this entity? (place, orders, tables)
	- does author have sufficient permissions for entity? (admin, regular, guest)
	- existence of parent entity (business, place, table)
- authorization and jwt service (handles roles and tokens)
- notification service (communication with redis)
- and many others.

Services map given models from database into appropriate DTOs for controllers via Automapper tool, though it will be done manually in the future.

All requests that fail validation or business checks throw self-explanatory exception that is forwarded to exception handling middlewares that handle client messages and appropriate logging.

#### Repositories
Each database entity has a corresponding model with navigation properties configured.
Annotation is done with attributes from which EF creates database schema.
There is a Generic repository that implements basic features, such as add, delete, update and getall.
Custom reads and joins is encouraged to be done with custom repositories that inherit from main one.

### Utility and etc.
Outside of "onion" architecture, there are additional utility classessuch as for SignalR Hub communication.
---

#### **Database**

The application uses **PostgreSQL** as the primary data store. It's accessed through **Entity Framework Core (EF Core)**, enabling strong typing and LINQ-based querying in the service layer. The schema includes models like `Tables`, `Orders`, `Staff`, `Guests`, and more, designed to reflect real-world relationships in the restaurant domain.
Database has appropriate role-based access and follows normalization rules to a degree.


![Untitled (1)](https://github.com/user-attachments/assets/9299feb1-07c7-42c5-8029-df5a340d2de6)


---

#### **Cache & Realtime Communication**

**Redis** is used as a lightweight in-memory cache and pub/sub mechanism for semi-permanent data (notifications in this case). 
It plays a central role in:
- Managing pending table notifications (e.g. "Call waiter")
- Enabling real-time staff alerts via **SignalR**, so staff instantly receive guest requests without polling
- Currently, notifications are saved as hashset per each table, which allows efficient fetching and altering of entries.
- This is the only component stored outside of Azure stack (currently on Upstash) for financial reasons.

---

#### **CI/CD**

The project uses **GitHub Actions** to automate continuous integration and deployment tasks:

- Build validation and test execution on every commit
- Docker image builds and push to container registry (on MR)
- Linting, SonarCloud analysis, and testing deploy
- Migration and Deploy to Azure (on MR)

These pipelines ensures that every code change is tested, reviewable, and deployable with minimal friction.

---

#### **Deployment**

Local and Test Deployments are handled using **Docker Compose**, which orchestrates the frontend, backend, PostgreSQL, and Redis services. 
This setup:

- Supports both local development and GitHub deployment
- Ensures consistency across environments
- Makes onboarding new developers simple by providing a reproducible infrastructure

![image](https://github.com/user-attachments/assets/ac1a686a-4176-4faf-9efc-34e22530fee8)


In Production, we use dedicated GitHub action that applies migrations to database and deploys both frontend and backend containers from private GitHub image repository to Azure container services.

![image](https://github.com/user-attachments/assets/2041c5bf-6a82-4194-82bb-d326e5bf12e9)


----

#### Additional tools and resources
- Figma: https://www.figma.com/design/9skQgT6qOISLZYrR51RInZ/Coffee?node-id=63-169&p=f&t=Km4OHyCgoWnb1KUA-0

![image](https://github.com/user-attachments/assets/22ed49fa-c75e-42fd-88fc-6db190f706b3)

- SonarCloud: https://sonarcloud.io/project/overview?id=mdabcevic_mk2

![image](https://github.com/user-attachments/assets/7fa5ee42-c88b-4114-b86c-95433f8810ec)

