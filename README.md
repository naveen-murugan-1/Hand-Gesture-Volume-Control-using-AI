# AI Hand Gesture Volume Control

This is a web application that allows users to control media volume using hand gestures through the webcam.
The project uses a machine learning model trained with Teachable Machine and runs directly in the browser using TensorFlow.js.

## Live Demo
Try the project here
👉 https://naveen-volume-adjust-using-video-gest.netlify.app/

## How it Works

1. Start the webcam.
2. Upload an audio file.
3. Show hand gestures in front of the camera.
4. The AI model detects the gesture and adjusts the volume.

## Features

- Real-time hand gesture recognition
- Webcam-based interaction
- Volume control using gestures
- Currently supports audio playback
- Can also support video playback with a small code modification
- Runs completely in the browser

## Supporting Video Playback

This project currently controls the volume of an audio element.  
However, it can also be used to control video volume.

**To enable video support:**

1. Replace the `<audio>` element with a `<video>` element in the HTML.
2. Update the file input to accept video files.
3. The same gesture logic will control the video volume since both audio and video use the `.volume` property in JavaScript.

## Technologies Used

- HTML
- JavaScript
- TensorFlow.js
- Teachable Machine

## Learning Outcome

This project helped me understand how machine learning models can be integrated into web applications to build interactive AI-powered interfaces.
