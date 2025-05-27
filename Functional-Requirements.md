__v0.2__


# FR1: Authentication and Authorisation
- FR1.1: Users should be able to register an account
	- FR1.1.1: Users should be able to register with an email address
	- FR1.1.2: Users should be able to register with their phone number
- FR1.2: Users should be able to log into their account
- FR1.3: Users should be able to logout of their account
# FR2: Account Management
- FR2.1: Users should manage account settings
	- FR2.1.1: Users should be able to switch their account between private/public
	- FR2.1.2: Users should be able to toggle their Geolocation to On/Off
- FR2.2: Users should be able to edit their credentials such as email, phone number or password
- FR2.3: Users should be able to see users that sent them friend requests
- FR2.4: Users should be able to decline Friend Requests
# FR3: Animal Identification
- FR3.1: Users should be able to identify animals by using their camera
	- FR3.1.1: Identification by uploading an image
	- FR3.1.2: Identification in real-time by using the apps camera interface
- FR3.2: Users should be able to identify animals via audio
	- FR3.2.1: Identification by uploading an audio clip to the app
	- FR3.2.2: Identification in real-time by making use of the users microphone
# FR4: Discovery
- FR4.1: Users should be provided information on animals once identified
- FR4.2: Interactive Geolocation System
	- FR4.2.1: Users should be able to view a map
	- FR4.2.2: The map should have pins of locations where animals were identified
	- FR4.2.3: Pins should be interactable and Post's information on the sighting
- FR4.3: Users should be provided a Bestiary
	- FR4.3.1: It should contain all of the animals the app is able to identify
	- FR4.3.2: Animal icons should be interactable
		- FR4.3.2.1: All the information should be displayed to the user once interacted with
# FR5: Social Platform
- FR5.1: Provide Post functionality for identifying animals
	- FR5.1.1: Users should be able to Post images of identified animals
	- FR5.1.2: Protected animals may not be allowed to be posted by the app
	- FR5.1.3: Users should be able to remove their own posts
	- FR5.1.4: Users should be able to report unsafe posts
- FR5.2: Users should be able to interact with other User profiles
	- FR5.2.1: Users should be able to view other user profiles
	- FR5.2.2: User profiles should only show content if the user's profile is set to public
	- FR5.2.3: Users should be able to send Friend Requests to other users
- FR5.3: Users should control what is displayed on their posts
	- FR5.3.1: If Geolocation should be shared
	- FR5.3.2: Description of Posts
# FR6: User Management
- FR6.1: User details should be securely transmitted
- FR6.2: User details should be Securely Stored
- FR6.3: Users should be prompted for access to their devices for certain features to be enabled
	- FR6.3.1: Prompted for Camera access
	- FR6.3.2: Prompted for Microphone access
	- FR6.3.3: Prompted for Media Album access
	- FR6.3.4: Prompted for Geolocation access 

# FR7: Admin Functionalities
- FR7.1: Admins should be able to view reported posts
- FR7.2: Admins can delete posts deemed unsafe
- FR7.3: Admins can view AI model performance statistics
- FR7.4: Admins should be able to view usage statistics
	- FR7.4.1: Uploads
	- FR7.4.2: Animal Identifications
- FR7.5: Admins should have normal user functionalities

# FR8: AI Model Integration
- FR8.1: The system should log AI model predictions and results
- FR8.2: The system should display performance metrics of the model, like accuracy, precision and other related performance metrics

# FR9: Notifications
- FR9.1: Friend requests notifications
- FR9.2: Notifications for animals being followed and spotted near the user
- FR9.3: Notifications if a users post has been removed or delayed before postings