## Project Overview
Betel leaf cultivation plays a vital role in agriculture and livelihoods across South Asia. Early and accurate disease detection is crucial for minimizing crop loss.
This project provides an end-to-end intelligent solution that allows users to upload an image of a betel leaf or vine and receive a disease classification with a confidence score.

## Project View
<img width="1350" height="592" alt="Image" src="https://github.com/user-attachments/assets/27821a7a-a1f4-43bc-b209-4c12802512be" />
<img width="1341" height="594" alt="Image" src="https://github.com/user-attachments/assets/3f2b7ef2-749e-4b7b-9b85-c49cc7663ff9" />

## Key Features
1. Image upload with live preview (React)
2. Real-time prediction using a deep learning model
3. REST-based communication between frontend, backend, and model
4. Confidence score for each prediction
5. Clean, responsive UI focused on usability
6. Modular and scalable system architecture

## System Architecture
<img width="403" height="308" alt="Image" src="https://github.com/user-attachments/assets/5c456fa4-68ca-47b9-bffa-dd5e26b4ecd8" />

## Tech Stack
# Frontend
1. React (Create React App)
2. Material-UI (MUI)
3. Axios
4. JavaScript, HTML, CSS

# Backend
1. FastAPI
2. Python
3. NumPy, Pillow
4. REST API
   
# Model Serving
1. TensorFlow
2. TensorFlow Serving (Docker-based)
3. CNN-based classification mode
4. Docker

## Supported Classes
1. Spot Disease
3. Rot Disease
3. Healthy Leaf
4. Healthy Betel Vine
5. Dried Leaf

## Application Workflow
1. User uploads an image through the React UI
2. Frontend sends image to FastAPI backend
3. Backend preprocesses the image and forwards it to TensorFlow Serving
4. Model returns prediction probabilities
5. Backend maps prediction to the class label
6. Frontend displays disease name and confidence

## Author
Tahajib Jakir Khan
Portfolio: https://tahajib.netlify.app/
Email: tahajibjakirkhan00@gmail.com
