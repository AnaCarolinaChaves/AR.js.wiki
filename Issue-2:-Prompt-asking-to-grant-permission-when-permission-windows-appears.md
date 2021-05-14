# Prompt asking to grant permission when permission windows appears

## Issue
This issue was something we notice when testing the software and it is not on its GitHub issue page.
This issue was happening only on Safari on iOS 13 and superior.  
The program behaviour that inspires this fix was, when using certain libraries, before asking to grant camera permissions, an alert was being emitted asking to touch the screen after the camera permission alert, to activate geolocation, without asking or even give the option, to grant that permission.


## Requirements
* As a user, I want to use the system with the minimum number of alerts in order to have a good experience.
* As a user, I want to be asked to grant some type of permission.

IMAGENS

## Source code files
This fix was applied to two source code files, **aframe/src/location-based/gps-projected-camera.js** and **aframe/src/location-based/gps-camera.js**. When they are build three files are created/updated: 
**aframe/build/aframe-ar.js**, **aframe/build/aframe-ar-nft.js** and **aframe/build/aframe-ar-location-only.js**.
