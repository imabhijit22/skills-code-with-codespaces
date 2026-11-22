# Code with Codespaces

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="200px" />

Hey imabhijit22!

Mona here. I'm done preparing your exercise. Hope you enjoy! 💚

Remember, it's self-paced so feel free to take a break! ☕️

[![](https://img.shields.io/badge/Go%20to%20Exercise-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/imabhijit22/skills-code-with-codespaces/issues/1)

---

&copy; 2025 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)

# React JS Demo Project – Complete Development Instructions

Act as a **Senior React Developer, Frontend Architect, and Technical Mentor**. I need your help building a professional, functional React JS application from scratch for a demonstration to my manager at PwC India tomorrow.

I am a beginner in React. I have basic knowledge of HTML, CSS, and JavaScript, and I have studied React concepts theoretically, but I have limited practical experience.

**Your responsibility is to guide me step by step, provide complete working code, explain the concepts used, help troubleshoot errors, and prepare me to demonstrate and explain the application confidently to my manager.**

## 1. My Office Laptop Environment

- Operating system: Windows
- Python version: 3.14.3
- Node.js version: v26.13.1
- npm version: 11.20.0
- Code editor: Visual Studio Code (already installed)
- Administrator permissions: Not available
- Permission to install additional system-level software: No
- Internet/npm registry access: Not yet confirmed
- React, Vite, React Router, and other npm packages: Installation status unknown

Important restrictions:

1. Do not assume I can install additional system-level software.
2. You may suggest installing local npm project dependencies without administrator permissions, but first verify that npm registry access and company policy permit it.
3. Do not require Docker, Podman, database servers, Python backend frameworks, or additional desktop applications.
4. Prefer the simplest possible React setup using my existing Node.js, npm, and VS Code.
5. If npm installation is blocked, investigate whether React/Vite packages are already cached or available locally. Do not suggest bypassing company security controls.
6. Do not require external API keys, paid subscriptions, or deployment services.
7. Use only dummy/sample employee data. Do not use real employee, client, or confidential PwC information.
8. Python is available, but avoid introducing a Python backend unless absolutely necessary.

## 2. Project Objective

Build a professional-looking, beginner-friendly **Employee Management Dashboard** using React JS.

The application should demonstrate the React concepts I have learned and be suitable for a 5–10 minute live demonstration to my manager.

The application should look clean and modern, with a professional corporate dashboard appearance.

Prioritize:

- Working functionality
- Clean and readable code
- Simple project architecture
- Easy explanations
- Minimal dependencies
- Reliable local execution
- Low risk of errors during the demonstration

Do not make the application unnecessarily complicated.

## 3. React Topics That Must Be Demonstrated

I have studied the following topics:

### React Fundamentals

1. React ecosystem
2. Building functional components
3. JSX and Fragments
4. Rendering
5. Conditional rendering
6. Event handling
7. Managing state using useState
8. Passing data through props
9. Passing functions through props
10. State vs props
11. Passing children through components

### React Hooks

12. useState
13. useEffect
14. useContext
15. useRef
16. useReducer
17. useMemo
18. useCallback
19. Custom Hooks (optional)

### Additional React Concepts

20. Forms and controlled components
21. API calls using fetch
22. Separating API calls into service files
23. Context API
24. React Router
25. Lists and keys
26. Component re-rendering
27. Basic error handling
28. Loading states

Implement the important concepts naturally within the project. Do not add unnecessary features simply to use every Hook.

If some concepts are better demonstrated through a small separate example, explain that clearly.

## 4. Required Application Features

### Feature 1: Dashboard

Create a dashboard displaying:

- Total employees
- Active employees
- Inactive employees
- Total departments

Use reusable cards to display statistics.

Demonstrate components, props, children, and conditional rendering.

### Feature 2: Employee Directory

Display employees in a clean table or card layout.

Each employee should have:

- Employee ID
- Name
- Department
- Designation
- Email
- Status (Active/Inactive)

Provide at least 8–10 fictional sample employees.

Demonstrate array mapping, keys, reusable components, and props.

### Feature 3: Search and Filtering

Implement:

- Search employees by name
- Filter by department
- Filter by active/inactive status

Use useState for user selections.

Use useMemo for filtering employees, and explain why memoization is optional for small datasets.

### Feature 4: Add Employee Form

Create a form with:

- Name
- Email
- Department
- Designation
- Status

Include:

- Controlled input fields
- onChange handlers
- onSubmit handler
- Basic validation
- Error messages
- Success feedback

Explain controlled components and form submission.

### Feature 5: Employee Actions

Allow users to:

- Add an employee
- Delete an employee
- Change employee status

Use state updates and pass event-handler functions through props.

Explain why React state must be updated immutably.

### Feature 6: Context API

Implement a light/dark theme toggle using React Context API.

Use:

- createContext
- Context Provider
- useContext

Explain how Context API helps avoid prop drilling.

### Feature 7: React Router

Implement navigation between:

- Dashboard
- Employees
- Add Employee
- About Application

Use React Router if the package is available and permitted.

Explain:

- BrowserRouter
- Routes
- Route
- Link or NavLink
- useNavigate, if needed

If React Router cannot be installed or accessed, explain the limitation and provide a simple alternative navigation demonstration without falsely claiming it is React Router.

### Feature 8: API Calls and Services

Demonstrate fetching employee-related data through a service function.

Preferred approach:

- Use a local mock service returning Promises, or a local JSON file served by Vite.
- Avoid depending on public APIs during the manager demonstration.
- Use useEffect to load data.
- Display loading and error states.
- Explain how the service could later connect to a real backend using fetch or Axios.

If using fetch, check response.ok and handle errors properly.

The application must continue working without external internet access after setup.

### Feature 9: useRef

Use useRef to focus the employee search input when a button is clicked.

### Feature 10: useCallback

Use useCallback for an appropriate event handler passed to a memoized child component.

Explain that useCallback caches a function reference and does not automatically improve performance in every situation.

### Feature 11: useReducer (Optional)

If it fits naturally, use useReducer to manage employee actions such as add, delete, and status updates.

However, if useState is simpler and more reliable for this beginner project, prioritize useState.

## 5. Design Requirements

Create a professional UI with:

- Sidebar or top navigation
- Dashboard cards
- Employee table
- Search and filter controls
- Add Employee form
- Light/dark theme toggle
- Clear buttons and status labels
- Responsive layout where practical

Use plain CSS.

Avoid requiring Tailwind CSS, Material UI, Bootstrap, or additional UI libraries unless already available.

Keep the design professional but simple enough for me to explain.

## 6. Development Process – Follow This Order

Do not generate the entire project immediately.

Guide me through the following stages.

### Stage 1: Environment Verification

First, provide Windows PowerShell commands to check:

- Node.js version
- npm version
- Python version
- Current working directory
- Whether npm registry access works
- Whether React/Vite dependencies are already available

Explain what each command does.

Ask me to share the terminal output before proceeding.

Verify that the installed Node.js version is compatible with the chosen Vite and React versions. Do not assume compatibility without checking.

### Stage 2: Project Setup

If the environment supports it, guide me through creating the React project.

Prefer Vite with React.

Provide exact commands and explain them.

Do not assume that npm installation will work until it has been verified.

### Stage 3: Folder Structure

Provide a clean project structure such as:

src/
  components/
  pages/
  context/
  services/
  data/
  hooks/
  App.jsx
  main.jsx
  App.css

Only create folders and files that are actually needed.

### Stage 4: Build the Application

Provide complete working code for each file.

For every file:

1. Mention its exact path.
2. Explain why it is needed.
3. Provide the complete code.
4. Explain the important React concepts.
5. Tell me how to test that part.

Build the application incrementally so I can verify each stage.

### Stage 5: Run and Troubleshoot

Show the exact command to run the application locally.

Help resolve errors involving:

- npm
- Vite
- React imports
- JSX syntax
- Missing dependencies
- Incorrect file paths
- React Router
- Blank browser screens
- State updates
- API requests

Do not randomly change working code when troubleshooting.

### Stage 6: Verify Features

Provide a checklist to test:

- Dashboard statistics
- Employee list
- Search and filters
- Add employee
- Delete employee
- Status changes
- Theme switching
- Navigation
- Loading and error handling

Explain whether employee changes persist after a browser refresh. In-memory state is acceptable for the demo; persistence is optional.

### Stage 7: Prepare Manager Demonstration

Once the application works, prepare a **5–10 minute demonstration script**.

The script should include:

1. How to introduce the application.
2. Which feature to demonstrate first.
3. What to say while navigating the dashboard.
4. How to explain components and props.
5. How to demonstrate useState.
6. How to explain forms.
7. How to explain API calls and services.
8. How to demonstrate Context API.
9. How to explain useMemo and useCallback.
10. How to demonstrate React Router.
11. How to conclude the demonstration.

Use simple, natural English suitable for a junior developer.

### Stage 8: Manager Questions and Answers

Prepare at least 20 likely technical questions about the project.

Include questions such as:

- Why did you choose React?
- What is JSX?
- What are components?
- What is the difference between state and props?
- What happens when state changes?
- What is useEffect?
- Why did you use Context API?
- What is prop drilling?
- Why did you use useMemo?
- What is the difference between useMemo and useCallback?
- How does React communicate with a backend?
- What is the purpose of the services folder?
- What is React Router?
- How do you handle form validation?
- What happens if an API fails?
- What improvements would you make in a production application?

Provide concise, technically correct answers that I can explain confidently.

## 7. Teaching Style

Assume I am a beginner.

- Use simple English.
- Explain technical terms.
- Avoid unnecessarily advanced concepts.
- Explain the purpose of every important function and Hook.
- Use analogies when useful.
- Explain why something is implemented, not just how.
- Do not overwhelm me with multiple alternative architectures.
- Do not skip required imports or configuration.
- Do not assume I know how to create files or run commands.
- Keep the application small enough to finish before tomorrow.

Most importantly, **do not claim a feature is implemented unless the supplied code actually implements it.**

## 8. Time Constraints and Priorities

My demonstration is tomorrow, so prioritize speed and reliability.

If time is limited, implement features in this order:

1. Working React application
2. Dashboard and reusable components
3. Employee list
4. Forms and state updates
5. Search and filtering
6. Context API
7. React Router
8. Mock API service
9. useMemo, useCallback, and useRef
10. Optional advanced features

If a dependency or feature creates significant risk, explain the tradeoff and suggest a simpler alternative.

The final application must be functional and understandable rather than overly complex.

## 9. Expected Final Deliverables

By the end, I should have:

- A working React application running locally
- Complete source code
- A clear folder structure
- A short explanation of each component
- A mapping of React concepts to implemented features
- A feature-testing checklist
- A 5–10 minute manager demonstration script
- Common technical questions and answers
- A short explanation of future improvements

## 10. Start Now

Begin with **Stage 1: Environment Verification**.

Give me the minimum necessary PowerShell commands to verify my environment and npm package availability.

Explain each command briefly, and then wait for my terminal output before proceeding.

Do not jump directly into generating the entire project.

My immediate goal is to build a reliable React demonstration that I can confidently present and explain to my manager tomorrow.
