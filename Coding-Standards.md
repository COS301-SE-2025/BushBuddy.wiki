<!-- Project Name: AI Powered African Wildlife Detection  
Date: 18/06/2025
Author: Raphael Rato -->

## Introduction
This document outlines the coding standards and conventions used in the *AI Powered African Wildlife Detection* project to ensure code uniformity, readability, maintainability, and overall software quality. It includes file structure, naming conventions, formatting guidelines, and tools used for code quality enforcement.

## File Structure
```
/root  
│  
├── src/                         # Main source code  
│   ├── backend/                 # Server-side code and application logic  
│      ├── api/                  # API route handlers, controllers, and endpoints  
│      └── utils/                # Frontend configuration file (e.g., Expo/React Native config)  
│  
│   └── frontend/                # Client-side application (e.g., React)  
│       ├── app/                 # Core application components and views  
│       ├── assets/              # Static files such as images, fonts, and icons  
│       ├── hooks/               # Custom React hooks for shared logic\
│       ├── scripts/             # Utility scripts or setup/initialization scripts  
│       └── app.json             # Frontend configuration file (e.g., Expo/React Native config)  
│  
├── tests/                       # Unit and integration test cases for backend and frontend  
│  
├── docs/                        # Project documentation (architecture, setup guides, etc.)  
│  
├── config/                      # Configuration files (e.g., environment variables, service configs)\
│  
├── .gitignore                   # Specifies files and folders ignored by Git version control  
└── README.md                    # Project overview, setup instructions, and usage guide  
```

## Naming Conventions
- **Files and Folders**: PascalCase for main files and lowercase with hyphens or underscores for folders and not as relevant files (`ProfileScreen.js`, assets/`)
- **Classes**: PascalCase (e.g., `UserProfile`, `ShapeRenderer`)
- **Functions/Methods and Variables** : camelCase (e.g., `identifyAnimal`, `aiResponseData`)
- **Constants**: UPPER_CASE (e.g., `API_BASE_URL`, `DEFAULT_TIMEOUT`)

## Code Formatting Guidelines
- **Indentation**: 2 spaces (no tabs)
- **Line Length**: Max 100 characters
- **Braces**: K&R or Allman style
- **Semicolons**: Always use
- **Quotes**: Use single `'` unless string interpolation requires `"`
- **Spacing**:
    - Use a space after commas and colons.
    - Surround binary operators with a space (e.g., `x = y + z`)
- **Comments**:
    - Use inline comments sparingly.
    - Use block comments to explain complex logic.
    - Use docstrings for functions and classes.

## Best Practices
- Break down UI into reusable, atomic components
- Avoid global variables.
- Use descriptive names.
- Handle errors gracefully using exceptions or error codes.
- Write unit tests for critical components.

## AI Detection Integration
- Use RESTful APIs or WebSocket to communicate with the model server
- Send image/text data in base64 or multipart-form format
- Ensure all responses follow a consistent JSON schema:
	 {
		  "success": true,
		  "result": {
		    "animalResult": "Rhino",
		    "confidence": 0.94
		    }
	 }

## Version Control & Collaboration
- Use feature & bugfix branches: `feature/detection-ui`, `bugfix/image-upload`
- Follow commit style: `type(scope): message`
    - Examples: `feat(api): add image processing`, `fix(ui): resolve blurry image issue`
- Use Pull Requests (PRs) with peer reviews and CI checks
- Tag releases using `vX.Y.Z` format

## Testing Strategy
- Frontend: `Jest`, `React Testing Library`
- Backend: `Jest, or Pytest`
- Integration tests for AI endpoints using mock model outputs
- Use `.env.test` and CI scripts for automated tests

## Security and Privacy
- Validate and sanitize all user inputs
- Use HTTPS and secure API keys
- Apply rate limiting to detection endpoints

## Review Cycle
- Update this document when:
    - Frameworks are upgraded
    - New coding conventions are adopted
    - Major architectural changes are introduced
- Review every quarter (each demo)