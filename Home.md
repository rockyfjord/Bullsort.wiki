Welcome to the Bullsort wiki!

# About this Project
The goal of this project is to improve a business process utilizing an Android application. Members of the Fulfilment team at a notorious retail store appreciate the recent update to a proprietary Pack & Ship application, which allows up to fifty packages to be scanned at a time, but are still annoyed with the last part of the packing process. This task is unnecessary for smaller stores where all packages are scanned into a one or two pallet IDs. An application that could generate the container IDs that require sorting would increase efficiency, allow team members to pack and ship more orders, and free up time for other tasks.

# Design
The application will capture pictures of images and use Tesseract OCR to identify container IDs. We will use a simple regular expression to filter out unwanted data and generate all barcodes for the successful search. An android application is perfect for this because we need real-time processing of the image(s). Testing is a matter of making sure the application can recognize text from paper, other monitors, and at various resolutions. We've prototyped the app in Python and it can successfully extract the target data from a picture of the company's PDA devices.
* [Android Camera API](https://developer.android.com/guide/topics/media/camera): We recommend using the newer class camera2, which works on Android **5.0 (API level 21)** or greater. 
* Using the same process, an additional feature could be included to capture a location code (encoded in the format 01B 120F01) from camera output. A Java regular expression would extract the location from Tessaract text, and then the app would display the barcode on the result screen.

# Risks
Designing this application for Android will require our team to learn a new IDE. Thankfully, Android applications can be built with Java and is similar to the language use by USI - C#. Our team has limited testing of the application, because the Team Lead is not at work frequently enough for regular real-time testing. It is our goal to develop an application that works on hardware as old as 2016, but also makes the process seamless. All of these risks are mitigated by early and constant development.
Team is exploring the simplicity of Kotlin + CameraX module.