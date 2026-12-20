# Real-Time Face Recognition with Voice Announcement

## Project Overview
This project implements a real-time face recognition system using Python and Computer Vision.

The system identifies registered individuals through webcam input and announces their names using Text-to-Speech (TTS).

## Technologies Used
- Python
- OpenCV
- face_recognition
- NumPy
- pyttsx3

## Key Features
- Real-time face detection.
- Face recognition using facial encodings.
- Identification of registered individuals.
- Detection of unknown faces.
- Voice announcement of recognized names.
- Live webcam display with face labels.

## Project Workflow
1. Load registered face images.
2. Extract facial encodings.
3. Initialize the webcam.
4. Capture live video frames.
5. Detect faces in each frame.
6. Generate facial encodings.
7. Compare detected faces with registered faces.
8. Identify known and unknown individuals.
9. Announce recognized names using Text-to-Speech.
10. Display names with bounding boxes.

## How to Run

Install the required libraries:

```bash
pip install opencv-python face_recognition numpy pyttsx3
```

Create an `images` folder and add photographs of registered individuals.

Run the notebook or Python script.

Press `q` to exit the webcam window.

## Learning Outcomes
- Understanding face recognition.
- Working with facial encodings.
- Real-time video processing.
- Implementing Text-to-Speech.
- Integrating Computer Vision with audio output.

## Future Improvements
- Add a graphical user interface.
- Support multiple registered images per person.
- Improve face matching and error handling.
- Add voice announcements for unknown visitors.
- Integrate with an attendance management system.

## Disclaimer
This project is for educational purposes. Use facial images only with appropriate consent.
