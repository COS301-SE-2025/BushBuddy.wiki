*Version 1*
# Table of Contents

[Introduction](#introduction)

[Prerequisites](#prerequisites)

[Prerequisite Software Installation](#prerequisite-software-installation)

[Running and Deployment](#running-and-deployment)

[Further Reading](#further-reading)

# Introduction

This guide details all necessary steps and information needed to configure a user's system to install and run the BushBuddy system.
Follow these steps carefully to ensure successful installation.

## System Overview

<img width="424" height="377" alt="image" src="https://github.com/user-attachments/assets/193c0c35-9f3b-401f-ae35-a5ce7fa4acc4" />

**Please note** that this is a high-level diagram that is only used to
illustrate what the subsystems are and how they interact, it is subject
to change and a more in-depth explanation of the system architecture can
be found in the SRS document [here](https://github.com/COS301-SE-2025/AI-Powered-African-Wildlife-Detection/wiki/SRS-Document).

# Prerequisites

## Hardware requirements

| Component | Minimum           | Recommended        |
|-----------|-------------------|--------------------|
| CPU       | 2 GHz, Dual core  | 2.5 GHz, Quad core |
| Memory    | 4 GB              | 8 GB               |
| Other     | Webcam and microphone                  |

## Software requirements

| Software                 | Version   | Download                                                                                                                                                                                                                                                                                                                                                                                                 |
|--------------------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Operating System         |           | Windows 10/11<br>MacOS 15 Sequoia<br>Linux (64-bit)                                                                                                                                                                                                                                                                                                                                                       |
| Web Browser              |     Latest      | Google Chrome (Latest): [Chrome Download](https://www.google.com/aclk?sa=l&ai=DChsSEwje3Y6-8ZGPAxUErIMHHV-JM5cYACICCAEQARoCZWY&ae=2&co=1&ase=2&gclid=Cj0KCQjw-4XFBhCBARIsAAdNOkt-2_39txUIRGJLImexdNdcK7efk_uEjky9-2fW9J7hrk3LGe82-fcaAuW0EALw_wcB&ei=gNChaOKsM-2C9u8Pl8ezoQs&category=acrcp_v1_87&sig=AOD64_0pYt2OAgTPuxmFOUKOz4H-H_jeHw&q&sqi=2&nis=4&adurl&ved=2ahUKEwji7Ie-8ZGPAxVtgf0HHZfjLLQQqyQoAHoECBwQDQ)<br>Safari ~18.5 (Latest): Built-in (MacOS only)<br>Firefox (Latest): [Download Firefox](https://www.firefox.com/en-US/?utm_campaign=SET_DEFAULT_BROWSER) |
| Git                      | 2.50.1    | [git-scm.com/downloads](https://git-scm.com/downloads)                                                                                                                                                                                                                                                                                                                                                   |
| NodeJS                   | 20.13.1   | [nodejs.org/en/download](https://nodejs.org/en/download)                                                                                                                                                                                                                                                                                                                                                 |
| npm (Node Package Manager)| 10.5.2   | Included with NodeJS                                                                                                                                                                                                                                                                                                                                                                                     |
| Python                   | 3.12.10   | [python.org/downloads](https://www.python.org/downloads/)                                                                                                                                                                                                                                                                                                                                               |
| pip                      | 25.0.1    | Included with Python                                                                                                                                                                                                                                                                                                                                                                                     |


Additionally, a text editor of your choice should also be used (**VS
Code** is recommended).

## Major Software Packages

 | Package   | Purpose                      | Version |
|-----------|------------------------------|---------|
| ReactJS*  | User Interface               | 18.2.0  |
| Axios*    | HTTP Requests                | 1.11.0  |
| Jest*     | Unit Testing                 | 29.6.2  |
| Bootstrap*| User Interface Styling       | 5.3.7   |
| Leaflet*  | Maps                         | 1.9.4   |
| Dotenv*   | Environment Variable Management | 17.2.1  |
| Bcrypt*   | Password Encryption          | 6.0.0   |
| Yolo v5   | AI Image Recognition         | 8.3.179 |


\* Installation of Javascript packages is automatically handled by npm.

# Prerequisite Software Installation

After completing these steps, you can commence to [Running and
Deployment](#running-and-deployment)

## Windows Installation

### Step 1: Install Git
<img width="527" height="388" alt="image" src="https://github.com/user-attachments/assets/ca61f271-d9ff-4eec-a5ae-5fc179ea2658" />

Go to [git-scm.com/downloads/win](https://git-scm.com/downloads/win) and
follow the instructions to install Git.

**Optional:** A Git GUI Client (such as [GitHub
Desktop](https://desktop.github.com/download/)) can additionally be
used, but following instructions will use the Git Command Line Tool.

### Step 2: Install NodeJS
<img width="595" height="478" alt="image" src="https://github.com/user-attachments/assets/96547952-a2cf-4d19-ab75-10c5ed29b5c4" />

Go to [nodejs.org/en/download](https://nodejs.org/en/download) and follow the
instructions to install NodeJS (Using the Windows Installer is
recommended).

### Step 3: Install Python

Go to <https://www.python.org/downloads/> and follow the instructions to
install the latest version of Python (pip is included in this
installation).

<img width="867" height="524" alt="image" src="https://github.com/user-attachments/assets/9ba6fb2f-d518-4657-9cb3-56479c16d88f" />

## Linux Installation

### Step 1: Install Git

Open the Terminal and run the following commands to install Git.

`sudo apt update`

`sudo apt install git`

### Step 2: Install NodeJS and npm

`sudo apt install node`

`sudo apt install npm`

### Step 3: Install Python and pip

`sudo apt install python3`

`sudo apt install python3-pip`

## MacOS Installation

### Step 1: Install Homebrewm (Optional)

Open the Terminal and run the following commands:

`$ /bin/bash -c \"\$(curl -fsSL
https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)\"`

### Step 2: Install Git

The following steps assume that Homebrew is used, for alternative
methods go to [here](https://git-scm.com/downloads/mac).

`$ brew install git`

### Step 3: Install NodeJS
<img width="529" height="425" alt="image" src="https://github.com/user-attachments/assets/9c0f3571-41a9-414e-ad1a-2ffdb849bd93" />

Go to <https://nodejs.org/en/download> and
follow the instructions (Downloading the .pkg installer is recommended).

### Step 3: Install Python and pip

Pip should automatically be installed along with Python using the
following command:

`$ brew install python`

# Running and Deployment

**Note:** All the following terminal commands use the Windows Commands
Prompt syntax, which may vary for Linux and MacOS users.

## Step 1: Clone the GitHub Repo

Open the terminal in your file location of choice and run the following
command:

`git clone https://github.com/COS301-SE-2025/AI-Powered-African-Wildlife-Detection`

After the repo has successfully been cloned, a new directory should be
created ("AI-Powered-African-Wildlife-Detection"), cd into that folder
and/or open it in your text editor of choice.

## Step 2: Setting up environment variables

### 2.1 Frontend environment variables

Create a file named **".env"** in the **"./frontend"** directory. This
file should have the following contents:

| Variable Name | Description              | Variable Value       |
|---------------|--------------------------|----------------------|
| REACT_APP_URL | The URL of the API used  | http://localhost:3000 |
| PORT          | The default port for the React app | 3001 |

Variable values can be configured to suit your environment.

### 2.2 API environment variables

Create a file named **".env"** in the **"./api"** directory. This file
should have the following contents:

| Variable Name    | Description                  | Variable Value             |
|------------------|------------------------------|----------------------------|
| ENVIROMENT       | Used for deployment on Render | dev or prod                |
| DATABASE_URL_ENV | The URL of the Postgres DB    | Connection string of your DB |
| JWT_SECRET       | Used for user authentication  | Any string of your choice  |
| ALLOWED_ORIGINS  | Used for CORS                 | http://localhost:3000      |

**Note:** Entries in a **.env** file have the following format:

`\<variable_name\> = \<variable_value\>`

For example: `ALLOWED_ORIGINS = http://localhost:3001`

## Step 3: Running the api

1.  In the terminal, cd into the **./frontend** directory.

2.  Run the following commands to install dependencies and run the api.

`npm install`

`npm run`

When the api starts running, it will print the following output to the
terminal

```
Restarting \'src/server.js\'

\[dotenv@17.2.0\] injecting env (4) from .env (tip: ⚙️ write to custom
object with { processEnv: myObject })

\[dotenv@17.2.0\] injecting env (0) from .env (tip: ⚙️ enable debug
logging with { debug: true })

\[dotenv@17.2.0\] injecting env (0) from .env (tip: 🔐 prevent building
.env in docker: https://dotenvx.com/prebuild)

Auth service is running on port 4001

Discovery service is running on port 4002

Sightings service is running on port 4003

Post service is running on port 4004

Server is running on port 3000

Database connected successfully
```

## Step 4: Running the AI model

1.  Install the latest version of the Yolo v5 package by running the
    following command:

`pip install yolo`

2.  To run the pre-trained model, naviagate to the **AI/python**
    directory and run the following command.

`python test_yolo.py`

> Alternatively, you can open the file in your text editor and a "run"
> button should appear, depending on the text editor and extensions
> installed.

In the "test_yolo.py" file an image is loaded as the model's input (on
line 9 to be exact), you can changes the default image entered from
there.

3.  Training data is fetched from the iNatrualist database in
    "**AI/python/fetch_images.py"**

4.  Images are annotated and prepared for training in
    "**AI/python/filter_annotations.py"** and
    "**AI/python/fix_annotations.py".**

## Step 5: Running the frontend

1.  In the terminal, cd into the **./api** directory and run the
    following commands:

`npm install`

`npm start`

On successful execution, the default browser should open and load the
application. The following console output should be printed:
```
\> bush-buddy@0.2.0 start

\> react-scripts start

. . .

Starting the development server\...

Compiled successfully!

You can now view bush-buddy in the browser.

Local: http://localhost:3001

On Your Network: http://192.168.56.1:3001

Note that the development build is not optimized.

To create a production build, use npm run build.

webpack compiled **successfully**
```

### Viewing the frontend on mobile devices

Although BushBuddy works fine on desktop browsers, it is intended for
mobile devices. To access the locally running version of the app, the
following steps can be followed:

1.  Any mobile device with the newest version of Chrome, Safari or
    FireFox can be used.

2.  Make sure your desktop and mobile device are connected to the same
    network.

3.  While the app is running on your desktop, open the mobile browser.

4.  In the console output, an address with your desktop's IP address and
    port will appear. In the above example, the address is: `http://192.168.56.1:3001`

5.  Enter the address in your mobile browser and BushBuddy should open,
    where it can be installed as a PWA.

**Note:** Viewing BushBuddy on a mobile device via your network is
highly dependent on your network and device setup and may not work, thus
it is not recommended. More info for troubleshooting can be found
[here](https://dev.to/jainilprajapati/how-to-test-your-react-app-running-on-localhost-directly-on-mobile-4k3g)
and
[here](https://www.geeksforgeeks.org/reactjs/how-to-view-react-app-in-a-different-devices/)
(You will need it).

# Further Reading

Now that BushBuddy is set up and running on your system, please see the
[User
Manual](https://drive.google.com/file/d/1GXb2neDk17QxZcIzZJT2WMMHPDZr_dVE/view?usp=drive_link)
to learn how to use and navigate the system.
