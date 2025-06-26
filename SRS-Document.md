*Version 2*

# Functional Requirements

## FR1: Authentication and Authorisation
- FR1.1: Users should be able to register an account
	- FR1.1.1: Users should be able to register with an email address
	- FR1.1.2: Users should be able to register with their phone number
- FR1.2: Users should be able to log into their account
- FR1.3: Users should be able to log out of their account
- FR1.4: Users should be able to reset their passwords

## FR2: Account Management
- FR2.1: Users should manage account settings
	- FR2.1.1: Users should be able to switch their account between private/public
	- FR2.1.2: Users should be able to toggle their Geolocation to On/Off
- FR2.2: Users should be able to edit their credentials such as email, phone number or password
- FR2.3: Users should be able to see users that sent them friend requests
- FR2.4: Friend Request Handling
	- FR2.4.1: Accepting friend requests
	- FR2.4.2: Declining friend requests

## FR3: Animal Identification
- FR3.1: Users should be able to identify animals by using their camera
	- FR3.1.1: Identification by uploading an image
	- FR3.1.2: Identification in real-time by using the apps camera interface
- FR3.2: Users should be able to identify animals via audio
	- FR3.2.1: Identification by uploading an audio clip to the app
	- FR3.2.2: Identification in real-time by making use of the users microphone
- FR3.3: (Optional)Identification confidence should be shown to the user after prediction
- FR3.4: (Optional) Users can confirm if the identification is correct

## FR4: Discovery
- FR4.1: Users should be provided information on animals once identified
- FR4.2: Interactive Geolocation System
	- FR4.2.1: Users should be able to view a map
	- FR4.2.2: The map should have pins of locations where animals were identified
	- FR4.2.3: Pins should be interactable and display information related to the sighting
	- FR4.2.4: Users should be able to filter the map(by animal type, date, etc)
- FR4.3: Users should be provided a Bestiary
	- FR4.3.1: It should contain all of the animals the app is able to identify
	- FR4.3.2: Animal icons should be interactable
		- FR4.3.2.1: All the information should be displayed to the user once interacted with
	- (Optional) FR4.3.3: Users should be able to favourite animals for faster access
	- FR4.3.4: Users should be able to search for animal in the bestiary
	- FR4.3.5: Users should be able to filter animals in the bestiary(by animal type for example)
- FR4.4: Users should be able to follow animals 
	- FR4.4.1: By making use of the bestiary after finding the animal 
	- FR4.4.2: After successful identification of an animal
- FR4.5: Users have a list/log of past animals they identified with the app

## FR5: Social Platform
- FR5.1: Provide Post functionality for identifying animals
	- FR5.1.1: Users should be able to Post images of identified animals
	- FR5.1.2: Protected animals locations may not be allowed to be shared in the post
	- FR5.1.3: Users should be able to remove their own posts
	- FR5.1.4: Users should be able to report unsafe posts
- FR5.2: Users should be able to interact with other User profiles
	- FR5.2.1: Users should be able to view other user profiles
	- FR5.2.2: User profiles should only display content when set to public
	- FR5.2.3: Users should be able to send Friend Requests to other users
- FR5.3: Users should control what is displayed on their posts
	- FR5.3.1: If Geolocation should be shared
	- FR5.3.2: Adding descriptions to their posts

## FR6: User Data Management
- FR6.1: User details should be securely transmitted
- FR6.2: User details should be securely stored
- FR6.3: Users should be prompted for access to their devices for certain features to be enabled
	- FR6.3.1: Prompted for Camera access
	- FR6.3.2: Prompted for Microphone access
	- FR6.3.3: Prompted for Media Album access
	- FR6.3.4: Prompted for Geolocation access 

## FR7: Admin Functionalities
- FR7.1: Admins should be able to view reported posts
- FR7.2: Admins can delete posts deemed unsafe
- FR7.3: Admins can view AI model performance statistics
- FR7.4: Admins should be able to view usage statistics
	- FR7.4.1: Uploads
	- FR7.4.2: Animal Identifications
- FR7.5: Admins should have normal user functionalities

## FR8: AI Model Integration
- FR8.1: The system should log AI model predictions and results
- FR8.2: The system should display performance metrics of the model, like accuracy, precision and other related performance metrics
- FR8.3: Model logs should only be accessible by admins
- (Optional following on FR3.4) FR8.4 System should allow for feedback loops from user validation to improve model accuracy
- (Optional following on FR8.2)FR8.5: AI inference latency should be tracked, and displayed

## FR9: Notifications
- FR9.1: Friend requests notifications
- FR9.2: Notifications for animals being followed and spotted near the user
- FR9.3: Notifications if a users post has been removed or delayed before postings
- FR9.4: Notifications if users received/accepted a friend request
- (Optional)FR9.5: Users should be able to be view a notification log/list

# Non-functional Requirements

## Scalability
The system should be able to handle multiple concurrent users and detection requests.

## Security
The system should use end-to-end encryption for user data, and also make use of access control in order to make sure users can't access anything they shouldn't be allowed to. The system should also protect endangered animals by not allowing geolocation data to be shared upon detection.

## Availability
The application should be able to be used by a wide audience, i.e. it should run smoothly and efficiently on most devices. The application should also make use of user-friendly elements that cater to the needs of many different users (e.g. support for screen readers for the visually impaired, etc.).

## Performance
The system should efficiently identify animals through images and/or audio and respond within an acceptable amount of time under typical load. To speed up the identification process, the application will have the option to use the AI locally to detect animals in real-time, which will be a toggleable option in order to maintain availability.

## Reliability
The system should have an accurate identification process to consistently make the correct detections. The system will have fall-back measures for redundancy and added reliability.

# Domain Model
![image](https://github.com/user-attachments/assets/89a5272d-0fad-47c8-b8c7-d292dfc8f5bf)

# Use-Case Diagrams
## Account Options
![image](https://github.com/user-attachments/assets/6f7b7112-4f6f-4321-81c3-523a3ca03e62)

## Animal Discovery
![image](https://github.com/user-attachments/assets/8c675c85-7ea5-455e-8517-9b2d01d8c9f8)

## Social Feed
![image](https://github.com/user-attachments/assets/cc71d105-fc21-4ffa-a135-8ea0e0afd384)

# User Stories
# 1. User Stories: User

## 1.1 AI Detection
| #   | User Story                                                                                   | Acceptance Criteria                                                                                                                                                                                                                                     |
| --- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | As a user, I want to upload an image so that I can identify what animal I see.               | - Prompt user for photo album access<br>- User can upload image<br>- App should identify what the animal                                                                                                                                                |
| 2   | As a user, I want to take photos by using the app, so that I don't need to upload the images | - Prompt user for camera access<br>- User can use their camera from within the app<br>- Model should be able to identify animals with the provided footage                                                                                              |
| 3   | As a user, I want to use my camera so that I can identify animals I see in real time.        | - Prompt user for camera access<br>- User can use their camera from within the app<br>- Live identification should happen(Identification without images).<br>- Model should be able to identify animals with the provided footage                       |
| 4   | As a user, I want to upload audio so that I can identify an animal by its call.              | - Prompt user for audio media access<br>- User is able to upload audio to the app<br>- App is able to identify animal by making use of the sound                                                                                                        |
| 5   | As a user, I want to use my microphone so that I can identify animal calls in real time.     | - Prompt user for microphone access<br>- User is able to use the app for real-time audio collection<br>- The app should be able to collect live audio input from the microphone<br>- The app is able to identify the animal based on the provided input |                                                       |
## 1.2 Animal Discovery
| #   | User Story                                                                                                                                               | Acceptance Criteria                                                                                                                                                                                                                             |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | As a user, I want to open up a map so that I can see where animals have been identified.                                                                 | - User can open a map in the App<br>-The map should provide pins of sightings<br>- Pin Symbols should be descriptive according to type of animal sighting<br>- Pins should be interactable<br>- Pressing a pin shows details about the sighting |
| 2   | As a user, I want to search and filter discoveries so that I only see discoveries that are relevant to me.                                               | - User can search discoveries by keywords (e.g., name, species, location)<br>- User can filter results by various criteria (example, animal type, date, proximity, etc)                                                                         |
| 3   | As a user, I want to browse through a lexicon of animals so that I can learn more about them.                                                            | - App should have bestiary containing all the apps animals<br>- Each animal in the bestiary is interactable<br>- Tapping an animal icon displays details (e.g., habitat, diet, interesting facts)                                               |
| 4   | As a user who has just identified an animal, I want to view detailed information about it, so that I don’t have to search for the information elsewhere. | - App should provide information when animals have been identified/discovered (Will be the same information as the Bestiary most likely)                                                                                                        |elsewhere.
| 5   | As a registered user, I want to see a history of my past discoveries so that I can revisit them at a later time.          | - The app stores all discoveries made by the user<br>- Users can view a list or timeline of their previous discoveries                                    |
## 1.3 Social Feed
| #   | User Story                                                                                                                      | Acceptance Criteria                                                                                                                                                                                                     |
| --- | ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | As a registered user, I want to create posts about identified animals so that I can share my discoveries with other users.      | - Registered Users can make posts<br>- Registered Users can allows posts to show the location where the post was taken                                                                                                  |
| 2   | As a registered user, I want to see other users' posts so that I can connect with people who are in my area.                    | - Registered Users can view other user posts<br>- Registered Users can filter posts( In this case, based on proximity)                                                                                                  |
| 3   | As a registered user, I want to add other users as friends so that I can get notified anytime they make a new discovery.        | - Registered Users can send/receive and accept/deny friend requests<br>- Registered Users can view sent/received friend requests<br>- Registered User will get notified if their friends make a post/discover an animal |
| 4   | As a registered user, I want to be able to see the location where a post was taken.                                             | - Registered Users can view location of posts<br>- Registered users can view locations                                                                                                                     |
| 5   | As a registered user, I want to be able to report posts that seem unsafe, so that animals and their locations can be protected. | - Registered Users can report posts<br>- Users must provide a message/reason with the report<br>- Reports are logged and associated with the reporting user for review                                                  |                                                         |
## 1.4 Account Options
| #   | User Story                                                                                                                | Acceptance Criteria                                                                                                                                       |
| --- | ------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | As a registered user, I want to follow specific animals so that I get notified anytime one of them is discovered near me. | - Registered users can follow specific animals<br>- Users receive notifications when a followed animal is discovered near their location                  |
| 3   | As a new user, I want to register with my email or phone number so that I can save my data and discoveries.               | - New users can register using an email address or phone number<br>- Upon registration, the app creates an account for saving discoveries and preferences |
| 4   | As a user, I want to set my account to public or private so that I can decide whether to share my data/discoveries.       | - Users can toggle account visibility between public and private<br>- Private accounts restrict others from viewing discoveries unless granted access     |

# 2. User Stories: Admin
## 2.1 Admin actions
| #   | User Story                                                                                                                                                | Acceptance Criteria                                                                                                                                                       |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | As an admin, I want to access logs from the AI model so that I can make sure it stays accurate and retrain or improve it if necessary.                    | - Admins can view AI model logs<br>- Admins can view statistics related to the AI model’s performance (e.g., confusion matrix, precision, accuracy, recall, etc.)         |
| 2   | As an admin, I want to access usage logs for uploads and detection so that I can see and understand usage trends.                                         | - Admins can view upload usage logs<br>- Admins can view Detection usage logs<br>- (Optional) Admins can view statistics on recent popular uploads or frequent detections |
| 3   | As an admin monitoring reported posts, I want to be able to remove posts that are unsafe, so that the locations of protected animals remain confidential. | - Admins can view a log/list of reported posts<br>- Admins can review reported content<br>- Admins can remove posts after reviewing them                                  |

# Technology choices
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

## Database: Firebase (Firestore / Realtime Database)

### Overview
Firebase is a serverless, NoSQL cloud database by Google offering real-time sync and offline support.

### Pros
- Real-time sync
- Built-in auth and offline support
- Scalable, serverless infrastructure
- Secure with access rules

### Fit for Our System
Perfect for live wildlife updates and requires no server management.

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
