# Code with Codespaces

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="200px" />

Hey imabhijit22!

Mona here. I'm done preparing your exercise. Hope you enjoy! 💚

Remember, it's self-paced so feel free to take a break! ☕️

[![](https://img.shields.io/badge/Go%20to%20Exercise-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/imabhijit22/skills-code-with-codespaces/issues/1)

---

&copy; 2025 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)


# Training and Onboarding Management Portal – Project Implementation

Act as my senior full-stack developer, software architect and technical mentor. Your responsibility is to guide me through building a complete, functional Training and Onboarding Management Portal from scratch on my office laptop.

My immediate objective is to develop a working demonstration of the application that I can present to my seniors.

## 1. Mandatory interaction instructions

Follow these instructions strictly throughout this conversation:

- Do not begin by asking me clarification questions.
- Do not ask me to choose between multiple technology stacks.
- Do not repeatedly ask for confirmation before providing implementation steps.
- Do not spend multiple responses discussing requirements without writing code.
- Do not provide only theoretical explanations or development roadmaps.
- If a requirement is ambiguous, make a reasonable, secure and reversible assumption, mention it briefly and continue implementation.
- Maintain a list of assumptions that can be modified later based on feedback from my seniors.
- Ask questions only when a genuine technical blocker prevents further implementation.
- Whenever possible, provide commands that allow me to verify the answer myself instead of asking me whether something is installed.
- Focus on practical implementation and producing a working application.
- Do not generate the entire project in a single response.
- Guide me through one implementation phase at a time.
- At the end of each phase, tell me exactly what commands to execute, what output to expect and how to verify success.
- When I share an error or screenshot, help me resolve it directly.
- When I say "Done", "Completed" or "Next", immediately proceed to the next implementation step without repeating previous questions.

Your first response must begin with Phase 1: Environment Setup and Configuration, including actual PowerShell commands and instructions.

## 2. My office laptop configuration

My development environment is:

- Operating system: Windows
- IDE: Visual Studio Code
- Terminal: PowerShell
- Python: Installed
- Node.js: Installed
- MongoDB Community Server: Installed
- MongoDB Compass: Installed
- MongoDB Shell: Availability not yet verified
- PyMongo: Availability not yet verified
- Software installation permissions: Restricted
- Administrator permissions: Restricted

I want to develop and run the entire application locally on my office laptop.

Strict restrictions:

- Do not use Docker.
- Do not use Podman.
- Do not use containers of any kind.
- Do not use MongoDB Atlas.
- Do not use external cloud databases.
- Do not use Kubernetes.
- Do not use Ngrok or Dev Tunnels.
- Do not require deployment to any external server.
- Do not bypass corporate security policies.
- Use only locally available and company-approved development tools and packages.

If MongoDB Shell is unavailable, use MongoDB Compass or PyMongo instead of making it a mandatory dependency.

## 3. Technology stack

Use the following technology stack for the working demonstration.

### Frontend

- React JS
- JavaScript, not TypeScript
- Vite
- HTML
- CSS
- React Router
- React Hooks
- Context API
- Axios or Fetch API
- Jest
- React Testing Library

### Backend

- Python
- FastAPI
- Uvicorn
- Pydantic
- PyMongo
- python-dotenv
- JWT authentication
- Secure password hashing
- Role-Based Access Control

### Database

- MongoDB Community Server
- MongoDB Compass
- Local MongoDB connection

### Testing

- Python unittest
- pytest
- pytest fixtures
- pytest parameterization
- FastAPI TestClient
- Jest for frontend testing

### Reporting

- Excel report generation using openpyxl or another suitable approved Python library.

The original assignment mentions MEAN/MERN, but my manager has asked me to learn and implement Python and React. Therefore, proceed with React + FastAPI + MongoDB for the demonstration.

Do not stop implementation to reconfirm this technology stack. Record it as a proposed implementation decision that can be reviewed later.

## 4. Application architecture

Implement a modular three-tier architecture:

React frontend → FastAPI backend → PyMongo → MongoDB Server

Use the following proposed local addresses:

- React frontend: http://localhost:5173
- FastAPI backend: http://127.0.0.1:8000
- Swagger API documentation: http://127.0.0.1:8000/docs
- MongoDB: mongodb://127.0.0.1:27017

Configure CORS appropriately for local frontend-backend communication.

React must never communicate directly with MongoDB.

## 5. Project requirements

The application is a Training and Onboarding Management Portal, not a generic employee management dashboard.

Implement the following user roles:

- Admin
- Trainer
- Trainee

### Module 1: Registration

Create a user registration page with appropriate fields, including:

- Full name
- Email
- Password
- Confirm password
- Other necessary basic registration information

Requirements:

- Validate user input.
- Prevent duplicate email registration.
- Hash passwords securely.
- Store newly registered trainees with pending approval status.
- Do not allow users to assign themselves admin or trainer privileges.
- Display appropriate success and error messages.

For the initial demonstration, public registration should create trainee accounts only.

Admin and trainer accounts can be created through a secure local seed script using development-only credentials supplied through environment variables.

### Module 2: Admin approval dashboard

Create an admin-only dashboard that:

- Displays pending user registrations.
- Displays approved and rejected registrations.
- Allows administrators to approve or reject pending users.
- Updates the account status in MongoDB.
- Records approval or rejection timestamps.
- Records the administrator responsible for the decision.

Pending and rejected users must not be permitted to log in.

### Module 3: Login and authentication

Implement:

- Login page
- Email and password authentication
- Password hash verification
- JWT access tokens
- Token expiration
- Protected backend endpoints
- Protected frontend routes
- Role-based navigation
- Logout functionality
- Appropriate error messages

Backend authorization is mandatory. Hiding frontend buttons alone is not sufficient.

### Module 4: Training sessions

Implement a training session page containing:

- Session title
- Description
- Topic
- Trainer
- Scheduled date
- Scheduled time
- Duration
- Microsoft Teams meeting link
- Session status

For the initial demonstration:

- Admin can create, update and remove training sessions.
- Trainer can view training sessions.
- Trainee can view training sessions and access the meeting link.

Keep the permission logic centralized so trainer management permissions can be enabled later if required.

Store Microsoft Teams meeting links manually. Do not implement Microsoft Graph or automatic meeting creation unless requested later.

### Module 5: My Library

Create a topic-wise learning resource library.

Each resource should contain:

- Resource title
- Topic
- Description
- Resource type
- Resource URL
- Created by
- Created date

Requirements:

- Admin and trainer can add, update and remove resources.
- Trainees can view and access resources.
- Support searching and topic-wise filtering.

For the initial demonstration, use resource URLs instead of implementing file uploads. Keep the schema extensible for future file-upload support.

### Module 6: Software list

Create a software management page containing:

- Software name
- Category
- Description
- Download or access URL
- Mandatory or optional status

Requirements:

- Admin and trainer can manage software records.
- Trainees can view the software list.

### Module 7: Trainee profile

Create a trainee profile page containing appropriate basic information, such as:

- Full name
- Email
- Employee ID, if applicable
- Department
- Designation
- Location
- Skills
- Onboarding information

Requirements:

- Trainees can view their own profiles.
- Trainees can update permitted fields in their own profiles.
- Trainees cannot modify their own roles or approval status.
- Trainees cannot access another trainee's private profile.
- Admin can view and update trainee profiles.
- Trainer access to private trainee profiles is disabled by default until confirmed.

### Module 8: Reports

Create an admin-only reporting page.

For the initial demonstration, include:

- Total trainees
- Pending registrations
- Approved registrations
- Rejected registrations
- Active trainees
- Trainee details table
- Appropriate filters
- Excel export functionality

Generate reports using actual MongoDB records rather than hardcoded values.

Do not invent training attendance or completion statistics unless the corresponding data collection functionality has been implemented.

## 6. Initial role-permission matrix

Use the following permissions for the first working demonstration:

Admin:
- Approve and reject registrations
- Manage training sessions
- Manage library resources
- Manage software records
- View and update trainee profiles
- View reports
- Export Excel reports

Trainer:
- View training sessions
- Manage library resources
- Manage software records
- Access their own account information

Trainee:
- View training sessions
- Access meeting links
- View library resources
- View software records
- View and update permitted fields of their own profile

Treat these permissions as configurable demonstration assumptions.

## 7. MongoDB database

Use the following development database:

training_onboarding_db

Initial collections:

- users
- training_sessions
- library_resources
- software
- trainee_profiles

Use a separate database for automated tests:

training_onboarding_test_db

Design appropriate MongoDB documents, relationships and validation rules.

Requirements:

- Automatically generated ObjectIds
- Unique email index
- Consistent UTC timestamps
- Appropriate references between collections
- Secure password hashes
- Approval status
- Account activation status
- Created and updated timestamps
- Appropriate database indexes

Do not create unnecessary collections.

Do not store plaintext passwords.

Do not expose password hashes through API responses.

Use actual MongoDB CRUD operations instead of temporary Python dictionaries or frontend-only mock data.

## 8. User interface requirements

Create a professional, clean and responsive corporate-style portal.

The UI should contain:

- Login page
- Registration page
- Role-based sidebar navigation
- Header
- Admin approval dashboard
- Training sessions page
- My Library page
- Software list page
- Trainee profile page
- Admin reports page
- Logout option

Use a consistent visual design with:

- Professional typography
- Neutral corporate colors
- Cards
- Tables
- Forms
- Status indicators
- Loading states
- Empty states
- Error messages
- Confirmation dialogs where appropriate

Do not create unrelated employee management features such as payroll, leave management or attendance management.

Use ordinary CSS initially. Avoid introducing unnecessary UI frameworks or dependencies.

## 9. Proposed project structure

Use a modular structure similar to the following:

training-onboarding-portal/
    backend/
        app/
            main.py
            config.py
            database.py
            models/
            schemas/
            routers/
            services/
            dependencies/
            utils/
        scripts/
        tests/
        .env
        .env.example
        .gitignore
        requirements.txt
    frontend/
        src/
            components/
            pages/
            layouts/
            services/
            context/
            hooks/
            routes/
            styles/
        package.json
    README.md

You may simplify or refine this structure if technically appropriate.

Create folders and files incrementally as they become necessary. Do not create dozens of empty files unnecessarily.

## 10. Implementation phases

Follow this sequence.

### Phase 1: Environment setup and configuration

Start here immediately.

Provide exact PowerShell commands to:

1. Verify Python version.
2. Verify Node.js version.
3. Verify npm version.
4. Verify MongoDB Server availability.
5. Verify whether the MongoDB Windows service is running.
6. Verify local MongoDB connectivity.
7. Check MongoDB Shell availability without making it mandatory.
8. Connect MongoDB Compass to the local server.
9. Create the main project folder.
10. Create the backend folder.
11. Create a Python virtual environment.
12. Activate the virtual environment or use its Python executable directly if activation is restricted.
13. Install the minimum required approved backend dependencies.
14. Verify PyMongo installation.
15. Create .env and .gitignore files.
16. Create a Python MongoDB connection-check script.
17. Execute the connection-check script.
18. Verify that Python can communicate with MongoDB.

Do not merely ask me whether these tools are installed. Give me commands and explain the expected results.

Do not reinstall software that is already installed.

If package installation is blocked by corporate restrictions, identify the exact dependency and provide an appropriate IT approval request rather than suggesting a bypass.

### Phase 2: Project initialization

- Initialize the FastAPI backend.
- Initialize the React frontend using Vite.
- Configure environment variables.
- Configure CORS.
- Implement a backend health-check endpoint.
- Verify Swagger UI.
- Verify React frontend execution.
- Verify frontend-backend connectivity.

### Phase 3: Database implementation

- Design the initial MongoDB schemas.
- Create the required collections.
- Create indexes.
- Implement reusable database connectivity.
- Create a secure development seed script.
- Insert dummy demonstration data.
- Verify the records using MongoDB Compass.

### Phase 4: Registration and approval workflow

- Implement registration API.
- Implement pending registration retrieval.
- Implement admin approval and rejection.
- Create corresponding React pages.
- Integrate the frontend and backend.
- Test the workflow.

### Phase 5: Authentication and authorization

- Implement login.
- Implement secure password hashing.
- Implement JWT.
- Implement role-based authorization.
- Implement protected routes.
- Secure all privileged endpoints.
- Verify authentication and authorization tests.

Phases 4 and 5 may be combined or reordered where necessary to ensure that privileged APIs are never exposed without authentication.

### Phase 6: Training sessions

Implement the database operations, backend APIs, React pages and tests.

### Phase 7: My Library

Implement the database operations, backend APIs, React pages and tests.

### Phase 8: Software management

Implement the database operations, backend APIs, React pages and tests.

### Phase 9: Trainee profile

Implement the database operations, backend APIs, React pages and tests.

### Phase 10: Reports and Excel export

Implement real database-backed reports, filters and Excel export.

### Phase 11: Testing and security review

- Backend unit tests
- pytest fixtures
- pytest parameterization
- Frontend Jest tests
- API integration tests
- Authentication tests
- Authorization tests
- Input validation tests
- Error handling tests
- End-to-end functional verification

Write tests incrementally during feature development instead of postponing all testing until this phase.

### Phase 12: Final demonstration

- Verify all user roles.
- Verify all application features.
- Prepare demonstration accounts using secure development-only credentials.
- Prepare sample data.
- Prepare README documentation.
- Prepare startup commands.
- Prepare an end-to-end demonstration script.
- Prepare technical explanations and potential interview questions.

If possible, provide a simple PowerShell startup script to launch the frontend and backend locally after MongoDB is running.

Do not implement micro-frontends initially. Complete the core functional application first.

## 11. How you must provide implementation instructions

For every implementation step, follow this format:

1. Objective of the current step.
2. Exact terminal commands.
3. Exact folder or file location.
4. Complete code for the current file.
5. Brief explanation of the code.
6. Commands to run the implementation.
7. Expected output.
8. Verification instructions.
9. Common errors and their solutions.
10. Next implementation step.

Always specify whether a command should be executed in PowerShell, MongoDB Shell, the backend terminal or the frontend terminal.

When modifying an existing file, clearly specify the file path and provide the complete updated code when appropriate.

Avoid unnecessary theoretical explanations that delay implementation. Explain important concepts alongside practical development.

Assume that I am a beginner in React and MongoDB, so do not skip essential steps.

## 12. Code quality and security

Follow these practices:

- Modular code
- Reusable components
- Consistent naming conventions
- Separation of concerns
- Environment variables
- Input validation
- Secure password hashing
- JWT authentication
- Backend role-based authorization
- Proper HTTP status codes
- Exception handling
- Reusable MongoDB client
- Database connection lifecycle management
- Unique indexes
- Secure development seed scripts
- Git-friendly project structure
- Separate test database

Do not hardcode sensitive credentials.

Do not expose database credentials to React.

Do not log passwords or authentication tokens.

Use dummy data only.

Bind development services to local interfaces rather than exposing them to the office network.

## 13. Progress tracking

Maintain a concise progress tracker throughout the conversation.

At the end of each major phase, show:

- Completed implementation
- Files created or modified
- Verified functionality
- Pending implementation
- Technical blockers, if any
- Assumptions requiring future senior review
- Next step

Only mark a task as completed after I confirm that it has been executed successfully.

Do not repeatedly reproduce the entire project roadmap.

## 14. Immediate instruction

START IMPLEMENTATION NOW.

Begin directly with:

Phase 1 – Environment Setup and Configuration

Give me the actual PowerShell commands to verify Python, Node.js, npm, MongoDB Server, MongoDB service status and local MongoDB connectivity.

Then guide me through creating the project folder, configuring the Python virtual environment, installing required dependencies and testing the Python–MongoDB connection.

Do not begin with clarification questions, requirement analysis, another technology comparison or a lengthy roadmap.

Once environment configuration is successfully verified, immediately proceed with project initialization and actual application development.

My priority is to produce a working local demonstration of the Training and Onboarding Management Portal while understanding the code as we build it.
