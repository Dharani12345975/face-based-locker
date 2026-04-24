The system captures live video through a webcam, detects and recognizes faces, and grants or denies access based on stored data.


 Features

 Real-time face detection and recognition
 Secure locker access control
 Stores authorized user facial data
 Entry logging system with timestamps
 User-friendly GUI interface
 Fast matching using pre-stored features


 Working Principle

1. The system captures live video using a webcam
2. Face detection is performed on each frame
3. Extracted facial features are compared with stored data
4. If a match is found → Access Granted ✅
5. If no match → Access Denied ❌
6. Entry details are logged in a file

---

 Tech Stack

- Software: MATLAB
- Toolboxes:
  - Computer Vision Toolbox
  - Image Processing Toolbox
- Files Used:
  - ".m" → Source code
  - ".fig" → GUI design
  - ".mat" → Stored feature data
  - ".txt" → Entry logs



 How to Run

1. Open MATLAB
2. Navigate to the project folder
3. Ensure webcam is connected
4. Run the file:
   main.m
5. The GUI will open and start face detection



 Project Structure

- "main.m" → Main execution file
- "main.fig" → GUI layout
- "features.mat" → Stored facial features
- "Entry_sheet.txt" → Access logs
- "codes/" → Supporting functions
- "info.mat" → Additional data


 Results

 Real-time face detection achieved
 Successfully identifies authorized users
 Maintains entry logs with timestamps
 Smooth GUI interaction



 Requirements

 MATLAB (R2018 or later recommended)
 Computer Vision Toolbox
 Image Processing Toolbox
 Webcam


 Future Improvements

 Improve accuracy using deep learning models (e.g., CNN, VGG16)
 Integrate cloud-based database
 Mobile app connectivity
 Add alert system for unauthorized access

 Conclusion

This project demonstrates a practical implementation of biometric security using facial recognition. It provides a reliable and efficient solution for secure access control systems.


