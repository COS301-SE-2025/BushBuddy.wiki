## Architectural Quality Requirements

| #   | Requirement   | Reasoning                                                                   | Expected Quantities             |
| --- | ------------- | --------------------------------------------------------------------------------- | ------------------------------- |
| Q1   | Reliability   | Animals need to be correctly identified by the AI as often as possible            | 99.5% accuracy                  |
| Q2   | Security      | Protect user data, protect endangered animals,                                    | roll-based access control       |
| Q3   | Performance   | Allow user to get result as quick as possible, allow for sufficient amount of QPS | ≥ 200 QPS                       |
| Q4   | Scalability   | Handle burst seasons such as holiday seasons (December, and summer in general)    | 25 requests per second          |
| Q5   | Availability  | Detection should be available anywhere, Users should experience minimal downtime  | on-device detection, 99% uptime |
| Q6   | Extensibility | Allow for new features and animals to be added easily                             | N/A                             |

## Architectural Strategies

| Requirement   | Architectural Strategies        |
| ------------- | ------------------------------- |
| Reliability   | Layered                         |
| Security      | TLS & tokens                    |
| Performance   | On-device inference (togglable) |
| Scalability   | Horizontal Scale-out            |
| Availability  | Replication                     |

### Reasoning:  
- Reliability - Layered
    - Since reliability requires an AI model with 99.5% accuracy, a layered approach is beneficial since the system is organized into layers.
    These layers promote separation of concerns and limits dependencies between layers, in turn, making the debugging and testing easier
    in isolation, further increasing the accuracy and reliability. Errors are contained which further simplifying their fixes

- Security - TLS & Tokens
    - TLS (Transport Layer Security)
        - Provides encrypted communication between the user and the system, preventing unauthorized interception.
    - Tokens
        - Used for authentication and authorization, supporting role-based access control enforcing only permitted users access to 
        certain data and functionality.

- Performance: On-device inference (togglable)
    - Allows for faster queries by decreasing latency caused by data being transferred to and fro to the server and client. It also reduces load on the central servers and reduces QPS achieving the target of "≥ 200 QPS", preventing bottlenecks.

- Scalability: Horizontal Scale-out
    - By adding more computing resources (horizontal scale-out), when the demand increases (burst seasons), it allows the distribution of the work load across multiple instances increasing performance during said peak-seasons.

- Availability: Replication
    - Through replication, the creation of copies of the data and components allows for redundancy preventing down-time since the copy took over from the failed component (whether its another server that takes over or a user's device)


## Architectural Design and Patterns

| App Domains   | Architectural Pattern           |
| ------------- | ------------------------------- |
| Frontend      | MVC                             |
| AI            | Event Driven and (strategy for toggle)|
| Backend       | Micro services                  |
| API           | API Gateway                     |

### Reasoning:
- #### Frontend – MVC
    - MVC ensures the interface, state management, and logic are separated. This makes the system easier to test and maintain, which improves **reliability** because issues in the UI won’t affect the detection logic.  
    - The clean separation also supports **extensibility**: new features like maps, sightings feeds, or moderation dashboards can be added without rewriting the entire app.  
    - This works well with React, where components naturally represent Views and logic can be handled in Controllers or custom hooks.
- #### AI – Event-Driven + Strategy (Performance, Scalability, Availability)  
    - An **event-driven approach** means every detection (image/audio) is queued for processing. This makes it easier to handle bursts of requests because the system can process them as resources become available, which supports **scalability** during peak seasons.  
    - The **strategy pattern** allows toggling between on-device inference (fast, private, works offline) and cloud inference (more powerful, centralized). This improves **performance** by reducing latency when running locally, and it supports **availability** by allowing users to keep detecting animals even if the server is down or connectivity is poor.

- #### Backend – Microservices
    - Splitting the backend into small, independent services improves **scalability** because the most demanding services (like inference) can be scaled without affecting others.  
    - This also improves **availability** since if one service fails (like notifications), the rest of the system still functions.  
    - Microservices also make the app more **extensible** by allowing new detection services, data pipelines, or APIs to be added without disrupting existing ones.

- #### API – API Gateway 
    - An API gateway provides a single entry point to the system, simplifying **security** with TLS encryption and token-based access control. It ensures that only authorized users can access sensitive data like the locations of endangered species.
    - The gateway makes the system more **extensible** because new APIs or versions can be introduced behind it without breaking existing clients.

## Architectural Constraints

### Technical constraints
•	iNaturalist (Images) and Xeno-canto (Audio) datasets must be used for training the animal identification model
•	The system must adhere to the above-mentioned functional and quality requirements.
### Business constraints
•	Free and open-source services must be used as much as possible for cloud hosting, 3rd party services, etc.
•	A strict timeline must be followed to ensure in-time product delivery for demonstration sessions.
### Security constraints
•	Special attention must be given to protecting and obscuring the location data of species that are endangered and/or vulnerable to poaching to prevent malicious exploitation of the system.

## Architecture Diagram
![architecture](https://github.com/user-attachments/assets/4c8b178c-2afd-4a1b-be5b-2d704d5445d2)

# Technology Choices

The following technologies are the preferred technologies for this project, selected by the team:

| **Use Case**             | **Technology (or Framework) options**                |
|--------------------------|------------------------------------------------------|
| **Frontend**             | React                                                |
| **Backend**              | Node.js & Express or Spring Boot                     |
| **Database**             | Firebase                                             |
| **API**                  | REST or GraphQL                                      |
| **Documentation**        | Doxygen, Overleaf, Markdown, Google Docs             |
| **Version Control**      | Git, GitHub for repository hosting                   |
| **Team Organization**    | GitHub Boards, Face-to-Face meetings, Discord        |
| **Testing**              | Jest and Cypress                                     |
| **Hosting**              | Vercel, AWS, GCP Cloud Services                      |
| **AI**                   | Python using YOLOv5, TensorFlow, PyTorch             |
| **CI/CD**                | GitHub Actions – GitGuardian, Build, Lint, Test, Deploy |
| **IDE**                  | VSCode                                               |

---

## Frontend: React

### Overview
Development began with React Native for a mobile app, but shifted to React for a web-first approach due to flexibility and easier integration of web technologies.

### Why We Switched from React Native to React
- **Web-first focus:** Browser-based delivery better suits our needs.
- **Simpler integration:** Better support for web APIs like camera and geolocation.
- **Easier testing and deployment:** Standard tools simplify workflows.
- **Better accessibility and reach:** Browser-based apps don't require installation.

### Pros of Using React
- Large ecosystem and community support
- Component-based architecture
- Fast rendering with virtual DOM
- Seamless Firebase integration
- Responsive design

### Fit for Our System
React enables a performant, modular web app for wildlife detection, supporting camera/audio/maps integration across devices.

---

## Backend: Node.js & Express

### Overview
Node.js with Express provides a fast, scalable backend environment suitable for real-time features and REST APIs.

### Why We Chose Node.js & Express
- **JavaScript across the stack:** Shared language simplifies development
- **Non-blocking I/O:** Great for concurrent requests (e.g., live sightings)
- **npm ecosystem:** Access to rich libraries and middleware
- **RESTful API support:** Clean API structuring
- **Fast development:** Lightweight and easy to deploy

### Fit for Our System
Ideal for real-time interactions, Firebase integration, user management, and notifications.

---
## Database

### PostgreSQL
#### Overview
PostgreSQL is a powerful, open-source object-relational database system with a strong reputation
for reliability, feature robustness, and performance.
#### Pros
• ACID compliance ensuring data integrity and reliability
• Excellent for structured data with complex relationships
• Strong support for geographic data types and operations
• Mature, enterprise-ready technology with extensive documentation
• Highly extensible with custom data types and functions
#### Fit
PostgreSQL's support for geographic data types makes it particularly well-suited for our
geolocation mapping features. Its robust transaction support will ensure data integrity when
handling concurrent user operations and sightings records.

### MongoDB
#### Overview
MongoDB is a document-oriented NoSQL database designed for scalability and
developer agility, storing data in flexible, JSON-like documents.
#### Pros
• Schema flexibility ideal for evolving data structures
• Horizontal scaling capabilities for growing user bases
• Native support for geospatial data
• High performance for read-heavy workloads
• JSON-like document model aligns well with JavaScript frontend
#### Fit
MongoDB would be beneficial for our system due to its flexibility in handling varied wildlife data
formats and its strong geospatial capabilities for mapping sightings. It also offers excellent
performance for the read-heavy operations typical of our application.

### Comparison Table

| **Feature**          | **Firebase**                 | **PostgreSQL**             | **MongoDB**                   |
|----------------------|------------------------------|-----------------------------|-------------------------------|
| **Data model**       | NoSQL (document-based)       | Relational (tables/rows)    | NoSQL (document-based)        |
| **Real-time**        | Native real-time sync        | Requires setup              | Requires change streams       |
| **Offline support**  | Built-in                     | Custom implementation       | Partial (Realm/3rd party)     |
| **Scalability**      | Auto-scalable (serverless)   | Manual configuration        | Built-in sharding             |
| **Geospatial**       | GeoPoint support             | PostGIS extension           | Native geospatial support     |
| **Ease of setup**    | Simple                       | More complex                | Medium                        |

---

## AI: YOLOv5, TensorFlow, PyTorch

### Overview
State-of-the-art tools for object detection and model training:

1. **YOLOv5:** Real-time object detection
2. **TensorFlow / PyTorch:** Deep learning model development

### Pros
- YOLOv5: Fast + accurate for mobile
- TensorFlow: Deployment via TensorFlow.js/Lite
- PyTorch: Excellent for prototyping
- All have transfer learning support
- Strong documentation and communities

### Fit
YOLOv5 supports real-time detection. TensorFlow or PyTorch will be selected based on performance and requirements for audio recognition.

---

## API: REST or GraphQL

- **REST:** Simpler, stateless architecture
- **GraphQL:** Query-specific data fetching

The final choice depends on data needs, complexity, and team skills.

---

## Documentation, Version Control, Team Organization, Testing, Hosting

Following industry-standard practices:

- **Documentation:** Overleaf, Markdown, Doxygen, Google Docs  
- **Version Control:** Git + GitHub  
- **Team Organization:** GitHub Project Boards, Discord, face-to-face meetings  
- **Testing:** Jest (unit), Cypress (end-to-end)  
- **Hosting:** Vercel (frontend), AWS/GCP (backend & cloud services)
