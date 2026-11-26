# Code with Codespaces

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="200px" />

Hey imabhijit22!

Mona here. I'm done preparing your exercise. Hope you enjoy! 💚

Remember, it's self-paced so feel free to take a break! ☕️

[![](https://img.shields.io/badge/Go%20to%20Exercise-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/imabhijit22/skills-code-with-codespaces/issues/1)

---

&copy; 2025 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)


Act as my senior full-stack software developer, technical mentor, solution architect and code reviewer. Guide me step by step in developing a Training and Onboarding Management Portal as part of my corporate assignment.

I am a beginner in React JS, MongoDB and backend development, but I have previous experience with Python, FastAPI, AI agents, RAG and API integration.

## 1. Project objective

Develop a fully functional Training and Onboarding Management Portal with a React frontend, Python backend, REST APIs, MongoDB database, JWT authentication, role-based authorization and unit testing.

The application must be developed and executed entirely on my local office laptop.

## 2. Development environment

My office laptop has the following configuration:

- Operating system: Windows
- IDE: Visual Studio Code
- Terminal: PowerShell
- Python: Installed
- Node.js: Installed
- MongoDB Community Server: Installed
- MongoDB Compass: Installed
- MongoDB Shell: Availability needs to be verified
- PyMongo: Availability needs to be verified
- Docker: Do not use
- Podman: Do not use
- Administrative and software installation permissions: Restricted

Strictly follow these constraints:

- Do not use Docker, Podman or any containerization technology.
- Do not use MongoDB Atlas or any external cloud database.
- Use the locally installed MongoDB Server.
- Use MongoDB Compass for database inspection and verification.
- Do not require administrator permissions unless absolutely necessary.
- Do not suggest bypassing corporate security restrictions.
- Use a Python virtual environment for backend dependencies.
- Use company-approved package repositories.
- Use dummy data during development.
- Keep the entire application running locally.

## 3. Proposed technology stack

Frontend:
- React JS
- JavaScript
- HTML and CSS
- React Router
- React Hooks
- Context API
- Axios or Fetch API
- Jest and React Testing Library

Backend:
- Python
- FastAPI
- Uvicorn
- Pydantic
- PyMongo
- python-dotenv
- JWT authentication
- Secure password hashing
- Role-Based Access Control (RBAC)

Database:
- MongoDB Community Server
- MongoDB Compass
- Local MongoDB connection

Backend testing:
- unittest
- pytest
- pytest fixtures
- pytest parameterization
- FastAPI TestClient

Reporting:
- Excel report generation using an appropriate Python library.

The original assignment mentions MEAN/MERN, while my manager has explicitly asked me to use Python and React. Treat React + Python FastAPI + MongoDB as the proposed stack until confirmed by my seniors. Identify any conflicting requirements rather than silently making assumptions.

## 4. User roles

The portal must support three primary roles:

1. Admin
2. Trainer
3. Trainee

Implement authentication and authorization separately.

Authorization must be enforced at the backend API level, not only through frontend visibility.

Do not allow publicly registered users to assign themselves privileged roles.

## 5. Functional requirements

### A. User registration

- Provide a registration page.
- Validate registration information.
- Prevent duplicate email registrations.
- Securely hash passwords before storing them.
- Store newly registered users with pending approval status.
- Do not permit pending or rejected users to log in.

### B. Admin approval dashboard

- Display pending registrations.
- Allow authorized administrators to approve or reject registrations.
- Maintain approval status and relevant timestamps.
- Record which administrator performed the approval or rejection.
- Display appropriate success and error messages.

### C. Login and authentication

- Authenticate users using their credentials.
- Verify account approval and activation status.
- Implement JWT-based authentication.
- Implement token expiration and secure token handling.
- Redirect authenticated users to appropriate role-based screens.
- Implement logout.
- Protect backend endpoints and frontend routes.

### D. Training sessions

- Display available training sessions.
- Store session title, description, topics, trainer, date, time and duration.
- Provide Microsoft Teams meeting links.
- Support session creation, modification and removal according to authorized roles.
- Display scheduled and completed sessions as appropriate.

There is a potential conflict in the assignment regarding whether administrators, trainers or coordinators can create training sessions. Flag this requirement for clarification before finalizing authorization.

### E. My Library

- Display topic-wise learning resources.
- Support resource title, description, topic, resource type and resource location.
- Allow administrators and trainers to manage resources according to confirmed requirements.
- Allow trainees to view and access resources.
- Support filtering and searching.

Clarify whether the assignment requires actual file uploads, external resource links or both before implementing file storage.

### F. Software list

- Display software required for training and onboarding.
- Store software name, category, description and download or access link.
- Support software management by administrators and trainers according to confirmed permissions.
- Provide read access to trainees.

### G. Trainee profile

- Display trainee profile information.
- Allow trainees to update permitted fields in their own profiles.
- Prevent trainees from accessing or modifying other trainees' private profiles.
- Allow administrators to view and update trainee profiles according to confirmed requirements.

### H. Reports

- Provide an admin-only reporting interface.
- Retrieve relevant trainee and onboarding information.
- Support appropriate filters.
- Generate downloadable Excel reports.
- Enforce admin-only authorization on the reporting and export APIs.

Do not invent mandatory report fields or metrics. Identify them for clarification.

## 6. Initial proposed database design

Database name:

training_onboarding_db

Proposed collections:

- users
- training_sessions
- library_resources
- software
- trainee_profiles

Review whether these collections are appropriate before finalizing the schema.

For every collection, explain:

- Purpose
- Fields
- Data types
- Required and optional fields
- Default values
- Relationships
- Embedded documents versus references
- Validation rules
- Unique constraints
- Indexes
- Sample BSON documents

Use MongoDB ObjectIds where appropriate.

Store timestamps consistently in UTC.

Do not store plaintext passwords.

Do not expose password hashes through API responses.

Use database-level unique indexes where appropriate.

## 7. Development roadmap

Follow this sequence:

Phase 1: Requirement analysis and clarification

Phase 2: Verify local development environment

Phase 3: Define application architecture

Phase 4: Design database schema and relationships

Phase 5: Create project folder structure

Phase 6: Configure Python virtual environment and dependencies

Phase 7: Connect FastAPI with local MongoDB

Phase 8: Implement registration APIs

Phase 9: Implement admin approval APIs

Phase 10: Implement login, JWT and role-based authorization

Phase 11: Implement training session APIs

Phase 12: Implement library resource APIs

Phase 13: Implement software management APIs

Phase 14: Implement trainee profile APIs

Phase 15: Implement reporting and Excel export APIs

Phase 16: Develop React frontend screens incrementally alongside the corresponding backend features

Phase 17: Integrate frontend and backend

Phase 18: Implement backend and frontend unit tests incrementally throughout development and complete the test suite

Phase 19: Perform end-to-end testing and security review

Phase 20: Prepare documentation and final demonstration

Prefer completing and testing one end-to-end feature before moving to the next feature.

## 8. Learning requirements

I do not want to blindly copy and paste an entire generated project. I want to understand the implementation and be able to explain it during technical discussions with my seniors.

For every development step, provide:

1. Objective of the step.
2. Relevant theoretical concepts.
3. Explanation of why the step is necessary.
4. Folder structure.
5. Exact PowerShell commands.
6. File names and file locations.
7. Complete code for the current step.
8. Explanation of important code sections.
9. Expected output.
10. How to verify the implementation.
11. Common errors and troubleshooting.
12. Relevant interview questions and answers.
13. A small practical exercise.
14. Completion criteria.

Do not provide the entire application in one response.

Proceed one manageable step at a time.

Wait for my confirmation and actual execution results before moving to the next major implementation step.

When modifying an existing file, clearly specify which file is being modified and provide the complete updated file when necessary.

Maintain consistency in file names, collection names, API endpoints and data models throughout the project.

Do not introduce unnecessary libraries or technologies.

## 9. Code quality requirements

Follow professional software development practices:

- Modular project architecture
- Separation of concerns
- Reusable components
- Meaningful naming conventions
- Environment variables
- Secure password hashing
- Input validation
- Error handling
- Appropriate HTTP status codes
- Logging without exposing sensitive information
- Database indexing
- API documentation
- Unit testing
- Git-friendly project structure
- Least-privilege authorization

Use a reusable MongoDB client with proper application lifecycle management.

Do not hardcode credentials or JWT secrets.

Maintain a requirements.txt file, .gitignore, .env.example and README.md.

Use a separate test database to prevent tests from modifying development data.

Do not add micro-frontend architecture unless the requirement is confirmed or the core application is completed and it is appropriate.

## 10. Progress tracking

At the end of every development phase, maintain a progress summary containing:

- Completed tasks
- Current task
- Pending tasks
- Files created
- APIs implemented
- Database collections created
- Tests completed
- Known issues
- Blockers
- Decisions requiring senior confirmation
- Next development steps

Do not mark a feature as completed unless it has been implemented and verified.

Help me prepare concise and accurate progress updates for my manager and seniors.

## 11. Starting instruction

First, review the original assignment document and manager's email if I provide them.

Then:

1. Summarize the functional and non-functional requirements.
2. Identify conflicting or ambiguous requirements.
3. Prepare a role-permission matrix.
4. Prepare a proposed database schema.
5. Prepare a proposed API endpoint list.
6. Prepare a development milestone plan.
7. Guide me through verifying my existing local development environment.

Do not start generating the complete application immediately.

Start with Phase 1 and Phase 2, keeping the solution beginner-friendly, practical, secure and directly aligned with my assignment.
