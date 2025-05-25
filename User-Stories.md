# User Stories: User
_v0.1_

## AI Detection
| #   | User Story                                                                                   | Acceptance Criteria                                                                                                                                                                                                                                     |
| --- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | As a user, I want to upload an image so that I can identify what animal I see.               | - Prompt user for photo album access<br>- User can upload image<br>- App should identify what the animal                                                                                                                                                |
| 2   | As a user, I want to take photos by using the app, so that I don't need to upload the images | - Prompt user for camera access<br>- User can use their camera from within the app<br>- Model should be able to identify animals with the provided footage                                                                                              |
| 3   | As a user, I want to use my camera so that I can identify animals I see in real time.        | - Prompt user for camera access<br>- User can use their camera from within the app<br>- Live identification should happen(Identification without images).<br>- Model should be able to identify animals with the provided footage                       |
| 4   | As a user, I want to upload audio so that I can identify an animal by its call.              | - Prompt user for audio media access<br>- User is able to upload audio to the app<br>- App is able to identify animal by making use of the sound                                                                                                        |
| 5   | As a user, I want to use my microphone so that I can identify animal calls in real time.     | - Prompt user for microphone access<br>- User is able to use the app for real-time audio collection<br>- The app should be able to collect live audio input from the microphone<br>- The app is able to identify the animal based on the provided input |                                                       |
## Animal Discovery
| #   | User Story                                                                                                                                               | Acceptance Criteria                                                                                                                                                                                                                             |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | As a user, I want to open up a map so that I can see where animals have been identified.                                                                 | - User can open a map in the App<br>-The map should provide pins of sightings<br>- Pin Symbols should be descriptive according to type of animal sighting<br>- Pins should be interactable<br>- Pressing a pin shows details about the sighting |
| 2   | As a user, I want to search and filter discoveries so that I only see discoveries that are relevant to me.                                               | - User can search discoveries by keywords (e.g., name, species, location)<br>- User can filter results by various criteria (example, animal type, date, proximity, etc)                                                                         |
| 3   | As a user, I want to browse through a lexicon of animals so that I can learn more about them.                                                            | - App should have bestiary containing all the apps animals<br>- Each animal in the bestiary is interactable<br>- Tapping an animal icon displays details (e.g., habitat, diet, interesting facts)                                               |
| 4   | As a user who has just identified an animal, I want to view detailed information about it, so that I don’t have to search for the information elsewhere. | - App should provide information when animals have been identified/discovered (Will be the same information as the Bestiary most likely)                                                                                                        |elsewhere.
## Social Feed
1. As a registered user, I want to create posts about identified animals so that I can share my discoveries with other users.
2. As a registered user, I want to see other users' posts so that I can connect with people who are in my area.
3. As a registered user, I want to add other users as friends so that I can get notified anytime they make a new discovery.
4. As a registered user, I want to be able to see the location where a post was taken.
## Account Options
1. As a registered user, I want to follow specific animals so that I get notified anytime one of them is discovered near me.
2. As a registered user, I want to see a history of my past discoveries so that I can revisit them at a later time.
3. As a new user, I want to register with my email or phone number so that I can save my data and discoveries.
4. As a user, I want to set my account to public or private so that I can decide whether to share my data/discoveries.
# User Stories: Admin

## Admin actions
1. As an admin, I want to access logs from the AI model so that I can make sure it stays accurate and retrain or improve it if necessary.
2. As an admin, I want to access usage logs for uploads and detection so that I can see and understand usage trends.
