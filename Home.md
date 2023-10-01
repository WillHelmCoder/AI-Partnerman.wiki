
# Entities:
## User:
### Properties: 
Id, Name, Email, Role (ADMIN, ENTREPRENEUR, INVESTOR), PasswordHash, ...
### Methods: 
ChangePassword(), AssignRole(), etc.
## Project:
Properties: Id, Name, Description, Entrepreneur (UserId FK), FundingGoal, CurrentFundingAmount, ...
### Methods: 
AddFunding(), CompleteFunding(), etc.

## Investment:
### Properties: 
Id, Investor (UserId FK), ProjectId, Amount, InvestmentDate, ...
### Methods: 
Refund(), etc.

## InvestmentConditions:
### Properties: 
Id, ProjectId, MinimumInvestmentAmount, MaximumInvestmentAmount, Terms, ...
### Methods: 
ValidateInvestment(), etc.
2. Value Objects:
Money: Amount, Currency.
Email: Value.
Terms: Description, Duration, ...
3. Aggregates:
UserAggregate: Contains User and its related logic.
ProjectAggregate: Contains Project, Investment, and InvestmentConditions and their related logic.
4. Domain Services:
InvestmentService: Handle the process of investing in a project.
UserService: Handle user-related logic, including role assignment.
5. Repositories:
UserRepository: CRUD operations related to the User.
ProjectRepository: CRUD operations related to the Project.
InvestmentRepository: CRUD operations related to the Investment.
Application Layer:
This layer translates domain logic into use cases, operations that users might perform.

Use Cases:
UserUseCases: Register, Login, ChangePassword, AssignRole, ...
ProjectUseCases: CreateProject, EditProject, FundProject, ...
InvestmentUseCases: InvestInProject, RefundInvestment, ...
Infrastructure Layer:
Data Access:
Using Entity Framework Core for ORM.
DbContexts for User, Project, and Investment.
Implement the repositories here, i.e., actual database operations.
Identity Management:
Integrating ASP.NET Core Identity for managing user authentication and roles.
Presentation Layer:
1. Blazor:
Components related to project browsing, details, and investment.
2. MVC:
Controllers and Views for user management, project management, and administrative tasks.
Process Flow:
User Registration & Login: User can sign up and be given a default role (Investor). An admin can later assign roles to users.
Project Creation: Entrepreneur creates a project, defines investment conditions.
Investment: Investors can see a list of projects, view details, and decide to invest based on the conditions set by the entrepreneur.
Admin Oversight: Admin can monitor all investments, users, and projects. Can intervene or modify if needed.
Considerations:
Security: Ensure authentication & authorization mechanisms are secure. Only entrepreneurs should be able to modify their projects, only admins should assign roles, etc.
Scalability: As the platform grows, ensure that the system can handle increased loads.
Transaction Management: Investment transactions should be atomic.
Notification System: Notify entrepreneurs when investments are made, notify investors of project updates, etc.
Reporting & Analytics: Admins and entrepreneurs might want insights into funding trends, investor behavior, etc.