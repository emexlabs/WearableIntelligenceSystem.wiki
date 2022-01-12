**THIS WIKI IS A WORK IN PROGRESS, SOME THINGS MENTIONED AREN'T YET TRUE OR IMPLEMENTED. PLEASE REFER TO THE README FOR NOW UNTIL THIS WARNING IS REMOVED**

# Documentation

Welcome to the WearableIntelligenceSystem (WIS) documentation wiki! Here, we provide an overview of what the system is, what it can do, how it works, how you can contribute, etc. If you're keen to start and just want a quick overview, go ahead and read the [Getting Started](https://github.com/emexlabs/WearableIntelligenceSystem/wiki/Home#Getting-Started) section below.

This is mainly written for developers and researchers. If you just want to use the WIS as a user, checkout the [README](https://github.com/emexlabs/WearableIntelligenceSystem), which describes how to get it set up.  

If you read through this and can't find an answer to your question, please [create an issue](https://github.com/emexlabs/WearableIntelligenceSystem/issues).

### What This Is

Checkout the main [README](https://github.com/emexlabs/WearableIntelligenceSystem) for a high level view of what the system is and what it's trying to accomplish.

As a user, the Wearable Intelligence System is the homepage for your smart glasses, with tons of built-in smart glasses apps, always available HUD information, and the ability to launch any third party app, all with voice control. It's an answer to the problem that there is good smart glasses hardware being released but no useful apps to use, easy way to control the device, or simple way to develop applications for these glasses. It's also an attempt at an egocentric operation system (OS), an OS which needs to work very differently because of the form factor, interface, and use cases that wearable applications demand.

# Getting Started

Ok, if you're here, you've already read the [README](https://github.com/emexlabs/WearableIntelligenceSystem). You're a developer, industry, start-up, or otherwise super user that doesn't just want the stock system.

If you are planning on making changes to the system, you'll need some basic knowledge of Android and Android Studio. If you've never used Android Studio before, we recommend you go run through [this tutorial](https://developer.android.com/codelabs/build-your-first-android-app#0) and then come back.  

If you are planning on running your own server, too, you'll need knowledge of Unix/Linux command line, web servers (Apache/Nginx), and Python. None of this is very complex or hard to learn, but you'll need some basic background to build it. If that's an issue, never fear, you can just use the [Emex Labs](https://emexwearables.com) backend, which is already setup and ready to go.  

Finally, if you upgrade the system in any way, **please** consider making a pull request, so everyone else can benefit from that change, too.  

### Abbreviations
These abbreviations will be used _everywhere_, so read them twice.

**WIS** - Wearable Intelligence System
**ASP** - Android Smart Phone  
**ASG** - Android Smart Glasses  
**GLBOX** - GNU/Linux 'Single Board Computer'/Laptop (just a regular old computer server)

### Required Devices/Hardware + Abbreviations
You'll need at least two pieces of hardware (consumer electronics) in order to run the system. We have three abbreviations for these devices that we'll use throughout the documentation:  

1. (REQUIRED) **ASP** - Android Smart Phone, currently supporting Android 9+
2. (REQUIRED) **ASG** - Android Smart Glasses, currently supporting Android 5.1 (version update coming soon)
3. (OPTIONAL) **GLBOX** - GNU/Linux Box, a linux laptop, single board computer, or cloud server

##### Officially Supported Smart Glasses
Vuzix Blade - Supported
Nreal Light - In development
Vuzix Shield - 
Epson Moverio BT200 - Previously supported, may still work

If you device isn't supported, [create an issue](https://github.com/emexlabs/WearableIntelligenceSystem/issues) and we will work towards supporting it.

### Install
##### User / Industry / Researcher Install

Please follow the instructions in the [README](https://github.com/emexlabs/WearableIntelligenceSystem) for how to get the system up and running. Note that the consumer facing application uses a server hosted by Emex Labs. If you want to use your own server, you'll need to follow the [developer setup and install](#developer-install) instructions.

##### Developer Install

If you're a developer and you want to build the system on your own machine, follow the instructions here. Remember that there are 3 main hardware components to this system, and each has its own build process.  

To install the system, you have three options:
1. USER INSTALL - Install the pre-built APKs on your ASP and ASG, and use the Emex Labs public GLBOX.
2. DEVELOPER INSTALL - Build your own APKs for ASP and ASG, and use the Emex Labs public GLBOX
3. DEVELOPER+ INSTALL - Build your own APKs for ASP and ASG, and setup your own GLBOX

##### 1. User Install

Head on back to the [README Install section](https://github.com/emexlabs/WearableIntelligenceSystem#Install) for instructions on how to install without any modifications to the application.

##### 2. Developer Install

1. Clone this repo:
```
git clone git@github.com:emexlabs/WearableIntelligenceSystem.git #clone main repo
git submodule update --init --recursive #clone submodules
```
2. [Setup and build the ASG app with Android Studio]()
3. [Setup and build the ASP app with Android Studio]()
4. Start the ASG app on the ASG and the ASP app on the ASP, then follow the WiFi hotspot section in [README Install section](https://github.com/emexlabs/WearableIntelligenceSystem#Install) to get the system running.

##### 2. Developer+ Install

1. Clone this repo:
```
git clone git@github.com:emexlabs/WearableIntelligenceSystem.git #clone main repo
git submodule update --init --recursive #clone submodules
```
2. [Setup and build the ASG app with Android Studio]()
3. [Setup and build the ASP app with Android Studio]()
4. Modify the ASP application at `comms/RestServerComms.java` and change the variable `serverUrl` to point to your GLBOX domain name or public IP address.
5. [Install and run the GLBOX]()
6. Start the ASG app on the ASG and the ASP app on the ASP, then follow the WiFi hotspot section in [README Install section](https://github.com/emexlabs/WearableIntelligenceSystem#Install) to get the system running.

## Voice Commands
 
## Technical Description

This system provides the foundation for a wearable computing suite consisting of connected Android Smart Glasses (ASG), Android Smart Phone (ASP) and a GNU/Linux box (GLBOX).

The ASG acts as wearable sensors (camera, microphone, etc.) and wearable display (waveguides, birdbath, etc.). The ASP is running a server which the ASG connects to and streams POV camera video over Wifi. The ASP also is running a MediaPipe machine learning pipeline on incoming sensory data. The GLBOX also connects to the ASG using a TCP socket and it handles transcription, voice command, and programmatic control of the ASG from within a Linux development environment.

## Install / Setup

#### **Please see the "Subcomponents" section for more details on how to complete each step.**

2. Turn on the WiFi hotspot on the ASP.
3. Connect the GLBOX and ASG to the ASP WiFi hotspot.
4. Start the life_live_captions Python server on the GLBOX.
5. Start the Mobile Compute app on the ASP.
6. Start the smart glasses app on the ASG.

## System Components  

### GNU/Linux Box

1. Follow *Setup* in gnu_linux_box/glbox_main_app/README.md
2. Activate virtualenv and launch app

```
cd gnu_linux_box
source venv/bin/activate #activate virtualenv
python3 main.py
```

The GLBOX (GNU/Linux Box (a computer running a GNU/Linux distribution operation system)) is part of the the Wearable Intelligence System that handles transcription, running commands, and saving memories.

Live Linux programmatic control of Android smart glasses running the Wearable Intelligence System app.

Run this on any laptop or single-board-computer running GNU/Linux.

### Android Smart Glasses

1. Open android_smart_glasses/smart_glasses_app Android app in Android studio.
2. Plug in Android Smart Glasses and build + flash to device using Android Studio.

The latest system is developed on a Vuzix Blade 1.5.

Running on another pair of Android AR/MR glasses could work without issue or porting could happen in 48 hours if the hardware is supplied.

### Android Smart Phone

1. Follow commands here to setup MediaPipe: <https://google.github.io/mediapipe/getting_started/install.html#installing-on-debian-and-ubuntu>
2. 
Run the following commands to build and run the app for the ASP:
```
cd android_smart_phone/mediapipe
./build_single_android.sh mediapipe/examples/android/src/java/com/google/mediapipe/apps/wearableai
```
3. Run the android_smart_phone/mobile_compute_app on any modern-ish Android smart phone (a good CPU/GPU is reccomended for MediaPipe graph) that can make a WiFi hotspot.

## Voice Commands

All voice commands must be preceded by a `wakeword`. A `wakeword` is any word you choose to "wake up" the system and start listening to commands, commands will only be run if they follow a wakeword. Set your own wakeword by adding it to wakewords.txt, or just use an existing `wakeword` from wakewords.txt.  Choose a `wakeword` that the Speech-To-Text system can reliably recognize.

`ask Wolfram <query>` - ask Wolfram Alpha a natural language <query>  
 
`add wake word <wakeword>` - add a new <wake word> to wakewords.txt  
 
`save speech` - save the transcribed speech to a file. This can be used to save ideas, thoughts, notes, reminders, etc.  
 
`switch mode <arg>` - switch the current mode of the smart glasses app.  
Currently available modes:  
- live life captions
- blank screen
- social mode
 
 ## Modes
 
 ### Live Life Captions
 
 Closed captions of everything you and those around you say. Live view of commands and commmand output. Nouns in transcripts are highlighted. Soon to be extended to give definition, summary, encylopedia, and NLP functionalities.
 
 ### Social Mode
 
 A social-emotional intelligence tool to be used in social situations. Live metrics about the social environment (eye-contact, facial emotion, high-level psychological metrics (e.g. stress, confidence, etc.)) overlaid on the users vision. Soon to extended with facial recognition (tie in to memory stream "Personal Person Database"), amalgamation (combine social information about everyone in the room), more metrics (drowsiness, believability (both ways), interest, etc.).
 
 ### Blank Mode
 
 Blanks out the screen, sleep mode.

## Demonstrate / Screen Share / Screen Mirror
To show your ASG or ASP screen to others (e.g. over video chat with "share screen") you can open a window on your computer that will mirror the ASG or ASP display. The steps to do so are:  

1. Install `scrcpy`: https://github.com/Genymobile/scrcpy
2. Run `scrcpy`

## Speech Recognition / ASR / Transcription

We use [Vosk](https://github.com/alphacep/vosk-api) for automatic speech recognition (ASR). This is because the system is high accuracy, runs locally on Android, and is almost completely open source. The audio data is streamed from the ASG microphone (connected Bluetooth SCO microphone) to the ASP, where's it transcribed by Vosk.

Audio streaming from ASG - `android_smart_glasses/.../AudioSystem.java`  
Audio receiving on ASP - `android_smart_phone/.../comms/AudioSystem.java`  
Vosk Speech recognition system - `android_smart_phone/.../speechrecognition/SpeechRecVosk.java`

#### Vosk Model

We use the main Vosk android model: `vosk-model-small-en-us-0.15` included as a dependency in the app.  

However we have successfully tested using both `vosk-model-en-us-0.22` and `vosk-model-en-us-0.22-lgraph`. The problem with `vosk-model-en-us-0.22` is that it makes the build time ~10 minutes because it's so large, which is unreasonable. For now we will use `vosk-model-en-us-0.22-lgraph`, and later we will change the system to automatically download `vosk-model-en-us-0.22` from our server so the model doesn't have to be packed into the APK, but we can get the best recognition possible. We may also want to give users option on which to use, as older/slow devices may have a hard time with the month 2Gb+ model that is `vosk-model-en-us-0.22`.

In case it wasn't clear - **all speech recognition runs locally, with no audio streamed over the internet**.

# ASP - Android Smart Phone

This app runs on any Android 9+ smart phone. We recommend significant computing power for the ASP, something like a Snapdragon 855+ or better, and something that supports WiFi sharing.

## Build
`android_smart_phone/main/` is the main Android application. Open and run this in Android Studio

mediapipe/ is the mobile/edge AIML system, which is a (stickied) fork of the Google MediaPipe library and Android example program. The holistic android app and holisitic graph have been extended to include a number of new neural networks and processes. 

If you want to edit the application, go here: `main/`
If you want to edit mediapipe library, go here: `mediapipe/`

You can either use the officially released APK (on Github or <emexwearables.com>) or build your own locally after following the instructions in the main README.md and then the instruction below:

## Install and build

### Main Application

Open, build, and run the app in `main/` from Android Studio, just like any other Android app.

### Mediapipe AAR

1. Follow these instructions to setup Bazel and MediaPipe: https://google.github.io/mediapipe/getting_started/android.html (including the external link on this page on how to install MediaPipe)
    - don't forget to follow these instructions on that same page: https://google.github.io/mediapipe/getting_started/install.html
3. Change the SDK and NDK in ./main/WORKSPACE to point to your own Android SDK install (if you don't have one, install Android Studio and download an SDK and NDK)
4. Run this command:
```
bazel build -c opt --config=android_arm64 --java_runtime_version=1.8 --noincremental_dexing --verbose_failures mediapipe/examples/android/src/java/com/google/mediapipe/apps/wearableai:wearableai;
```
5. You have now built the application!
6. For subsequent builds where you don't change anything in WORKSPACE file, use the following command for faster build:
```
bazel build -c opt --config=android_arm64 --java_runtime_version=1.8 --noincremental_dexing --verbose_failures --fetch=false mediapipe/examples/android/src/java/com/google/mediapipe/apps/wearableai:wearableai;
```

## Architecture

The system uses JSON IPC between the ASP and ASG.

#### Files
`MainActivity.java` - in charge of the UI, launching the background service
`WearableAiAspService.java` - where everything happens. This launches connections, moves data around, and stays alive in the background.
`ASGRepresentative.java` - a system that communicates with the ASG
`GLBOXRepresentative.java` - a system that communicates with the GLBOX

#### Comms/Events/Data

Data and function calls are passed around the application on an _event bus_. Right now, we are using RXJAVA as the event bus, with our own custom parsing, and all event keys can be found in `/commes/MessageTypes.java`.

Instead of calling functions directly, which requires passing many objects around and becomes too complex with a big system like this, we only pass around the "dataObservable" rxjava object, which handles sending data and triggering messages anywhere in the app. These events are multicast, so multiple different systems can respond to the same message.

* Soon, we'll move RXJAVA to Android EventBus

### Autociter - temporary note
For right now, the number we send references to is hardcoded in nlp/WearableReferencerAutocite.java. Change the line that says "PUT NUMBER HERE" to contain the phone number you wish to send to. This will soon be changed to be user-supplied value in the ASP ui.

Further, for now, to add references to your database, update the Csv in assets/assets/wearable_referencer_references.csv. This also will be moved to a user-facing ui shortly.
 
### Note / WARNING

There may be some issues with hard links to Android Studio executables in some Bazel configs in main/ app. We are working on making everything easy for dev setup, but if you get weird errors on running the above command, try to change hard links to point to your android studio/android sdk/android ndk, then make an issue on Github or reach out to cayden@emexwearables.com

## Speech Recognition / ASR / Vosk

We are using the vosk-api for local speech recognition.

Since we use our own model, we have our own android library with an assets folder that holds the model, and we import that android library as a dependency in our main app.


## Wearable AI Pipeline

[Google MediaPipe](https://github.com/google/mediapipe) is way to define intellgience graphs ("perception pipelines") which take input, do intelligence processing (by creating flow of data between machine learning models and hard coded functions known as "Calculators"). This app is built on the Google MediaPipe even though ./main/ is not currently tracking Google MediaPipe repo. In the future, if we want to pull in new work from the main MediaPipe repository, we will set things up again to track Google Mediapipe.

## Places / Scene Classification

This is a WIP. Detect/classify/recognize the scene/location/place from POV video.

Keras-VGG16-places365/ is the places365 system converted to a tensorflowlite model for our WearableAI graph that is currently running on the ASP

# Android Smart Glasses - ASG

This app runs on Android Smart Glasses (ASG). It's designed to be able to work on any pair of Android smart glasses. See [Officially Supported Smart Glasses](https://github.com/emexlabs/WearableIntelligenceSystem/wiki/Home#Officially-Supported-Smart-Glasses) for officially supported hardware.

### Build / Install / Setup

`android_smart_glasses/main` is the main Android application to run on the ASG.

Open `android_smart_glasses/main` in Android studio. Use Android Studio to build + run + upload to glasses + edit in Android Studio.

#### Android Smart Glasses Setup

In order to install the application from Android Studio to your ASG, you need to enable USB debugging on the ASG.   

This setup depends on your hardware. There is usually a similar method for all Android devices, with slights differences between hardware.

##### Vuzix Blade 
1. Go to "Settings" -> "System" -> "About" -> "Device Info" -> (swipe forward ten times)
2. Go to "Settings" -> "System" -> "Dev Options" -> "USB Debugging" -> (turn this on)

# GNU/Linux Box - GLBOX

There is already a publicly acessable GLBOX running at https://wis.emexwearables.com/api. You only need to follow these steps if you want to use your own server.

This is simply a cloud server, running Flask (a Python HTTP server) with Flask-Restful for API handling.

There are two main things:
`main_webserver.py` - the main web server which runs function for the mobile computer  
`main_socket.py` - this is being deprecated, but it contains a lot of the fundamental system that we are moving to the web server

### SETUP

1. Clone this repo
2. Make a virtualenv
3. `sudo apt install portaudio19-dev python3-pyaudio #for ubuntu 20/21`
4. Install requirements (`pip3 install -r requirements.txt`)
5. Install spacy NLP artifact: `python3 -m spacy download en_core_web_trf`
6. Make file `./utils/wolfram_api_key.txt` and paste your WolframOne App Id in there
7. Setup GCP to allow Speech to Text, make credentials for it, and place your JSON credentials at `./utils/creds.json`
8. Setup Microsoft Azure to allow Bing search API, get the key and paste just the key string in `./utils/azure_key.txt`
9. CHANGE THE KEY IN key.txt TO YOUR PRIVATE AES KEY
10. Run `main.py #dont do this without changing AES key in key.py`



If you follow the above steps above, follow the steps in the main README (connect GLBOX and ASG to ASP hotspot), and run Android apps on the ASG and ASP, you will be running the WIS.

## Software Engineering

- make the main.py just start up our services, shared queueus, and run a loop looking for new thread to start
    - should move `run_voice_command` into its own transcript/voice command processing class
    - should move `run_server` and associated ASG code into an ASG class - abstract away socket stuff from main
    - 

- need some kind of way to synchronize state between GLBOX and ASG. Some commands should only work in a specific mode/state, and we don't record the mode in the GLBOX right now - maybe GLBOX should be in charge of the mode and the ASG will ask for current mode on start

This has been thought through and attempted to make modular and customizable. However some things have become a bit too dependent (not modular enough.

The overall layout with the main thread simply starting up queues and threads is good. The communication scheme is ok, and could be improved. The modularity is mostly there, but moving functions into their own classes to further classify/modularize will help just to simplify the layout. The asg_socket_server should become just the ASG object, and that itself should import an asg_socket_server which doesn't understand what it's sending, just handles connetion, reconnetion, sending raw data.

None of these things are life and death and at some point it will be worthwhile to return to fix these things. For now, keep building on what we have, which is completely acceptable, and what this turns into will help us better understand the "perfect" way to structure in a few months time.

# Install / Setup - GLBOX

1. Clone this repo:
```
git clone git@github.com:emexlabs/WearableIntelligenceSystem.git #clone main repo
git submodule update --init --recursive #clone submodules
```
2. cd to `/gnu_linux_box/backend`
3. Make and activate a virtualenv. Example: `python3 -m virtualenv venv && source venv/bin/activate`
4. Install requirements (`pip3 install -r requirements.txt`)
6. Install spacy NLP artifact: `python3 -m spacy download en_core_web_sm`
7. Make file `./utils/wolfram_api_key.txt` and paste your WolframOne App Id in there. If you don't have a WolframOne App Id, [make one here](https://www.wolframcloud.com/). This is, right now, required for natural language queries.
8. (IGNORE UNLESS DEVELOPING WITH GOOGLE TRANSLATE OR GOOGLE SPEECH TO TEXT) Setup [GCP](https://cloud.google.com/gcp) to allow Speech to Text and Translation, make credentials for it, and place your JSON credentials at `./utils/creds.json`. This is used for speech to text and translation services.
9. Setup [Microsoft Azure](https://azure.microsoft.com/en-ca/) to allow Bing search API, get the key and paste just the key string in `./utils/azure_key.txt`. This is needed, for now, for Visual Search
10. Run `main_webserver.py`

If you follow the above steps above, follow the steps in the main README (connect GLBOX and ASG to ASP hotspot), and run Android apps on the ASG and ASP, you will be running the WIS on a local server. You must follow the below [Deploy](#deploy-glbox) steps to deploy this to the internet.

### Deploy GLBOX

This is arbitrary, do what works best for your stack, whether that be Nginx, Apache, etc. However, a ready to go setup is provided in this repo, and the steps are:

1. Setup a cloud connected Linux box (tested on Ubuntu 18 LTS AWS EC2) with a domain name or static IP that you can SSH into
2. Install Nginx: `sudo apt-get install nginx`
3. Enable Nginx: `sudo systemctl start nginx && sudo systemctl enable nginx`
4. Clone the repo at `/var/www/html` and ensure permissions are properly set for `/var/www/html`: https://askubuntu.com/questions/767504/permissions-problems-with-var-www-html-and-my-own-home-directory-for-a-website
5. Add the two .conf files at `gnu_linux_box/backend/deploy` to `/etc/nginx/site-available` and activate them with:
```
sudo rm /etc/nginx/sites-enabled/default
sudo ln /etc/nginx/sites-available/wis_backend.conf /etc/nginx/sites-enabled/
sudo ln /etc/nginx/sites-available/wis_ssl.conf /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```
6. Setup the backend to run by setting up virtualenv and installing requirements (follow the [Install / Setup] above)
7. Copy the .service file from `gnu_linux_box/backend/deploy` to `/etc/systemd/system`
8. Enable the service file with `sudo systemctl start wis_gunicorn && sudo systemctl enable wis_gunicorn`

### Testing Backend

##### Visual Search
Change url and image location as required
```
 (echo -n '{"image": "'; base64 ~/Pictures/grp.jpg; echo '"}') |
curl -H "Content-Type: application/json" -d @-  http://localhost:5000/visual_search_search
```

##### Text based queries
Change url and query text as required
```
curl -X POST -F "query=who's the president of the us" http://127.0.0.1:5000/natural_language_query -vvv
```

# Technical References / Technical Acknowledgements

- MediaPipe Graph: https://arxiv.org/abs/1906.08172
- Facial recognition from: https://github.com/shubham0204/FaceRecognition_With_FaceNet_Android
- Memory tools and database structure: https://github.com/stairs1/memory-expansion-tools

# Authors / Contributors

- Cayden Pierce - [emexwearables.com](https://emexwearables.com)
- you could be here, please consider contributing!





