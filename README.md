📷 QR Code Reader using Computer Vision

This project is a QR Code Reader built using Python and OpenCV, capable of scanning QR codes from both static images and a live webcam feed. It uses computer vision techniques to detect QR codes, decode their data, and visually highlight them in real time.

The project also includes a simple access control system, where scanned QR codes are verified against a whitelist and logged with timestamps.

🚀 Features

📁 Scan QR Codes from Images
Automatically detects and decodes QR codes from all images inside a directory.

🎥 Real-Time QR Detection via Webcam
Reads QR codes live using your system camera.

🔐 Access Control System

Grants access only to authorized QR codes listed in a whitelist.

Displays “ACCESS GRANTED” or “ACCESS DENIED” on the video feed.

📝 Logging System
Logs authorized QR scans along with date and time into a text file.

🖼️ Visual Feedback

Draws bounding boxes and polygon outlines around detected QR codes.

Displays decoded data in the terminal.

🛠️ Tech Stack

Python

OpenCV (cv2) – for image processing and webcam handling

pyzbar – for decoding QR codes

NumPy – for array and polygon handling

Matplotlib – for image visualization

QR-Reader-Project/
│
├── main.py               # Reads QR codes from image files
├── main_webcam.py        # Reads QR codes using webcam in real time
├── whitelist.txt         # List of authorized QR code values
├── log.txt               # Logs authorized access with timestamps
└── data/                 # Folder containing QR code images
