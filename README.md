#  SKIN DISEASE PREDICTION SYSTEM  

An AI-powered system that analyzes skin images to **detect and predict possible skin diseases** using machine learning and image processing techniques.  
This project aims to provide **quick preliminary diagnosis support** and improve accessibility to dermatological insights.

---

##  Features  

* **Image-Based Disease Detection** – Upload skin images or capture in real-time using camera for prediction
* **AI/ML Model Integration** – Uses trained model for classification  
* **Real-Time Prediction** – Instant results after image upload  
* **User-Friendly Interface** – Simple and clean UI  
* **Multiple Disease Detection** – Supports classification of various skin conditions  
* **Confidence Score Output** – Shows prediction accuracy  
* **Scalable System** – Can be improved with larger datasets  

---

##  System Workflow  

1. User uploads an image of the affected skin area  
2. Image is preprocessed (resize, normalization, etc.)  
3. Model analyzes the image  
4. System predicts the disease  
5. Displays:
   - Predicted disease  
   - Confidence score  
   - Basic precautions  

---

##  Demo  


### 🔹 Demo Video
https://youtu.be/rt9MOlChqPI 

---

## 🔹 Sample Output  

```plaintext
Uploaded Image: skin_sample.jpg  

Predicted Disease: Eczema  

```

##  Model Details  

* **Model Type:** Convolutional Neural Network (CNN)  
* **Training Platform:** Google Colab  
* **Dataset:** Skin disease image dataset  
* **Libraries Used:** TensorFlow / Keras / OpenCV  

---

## Tech Stack  

* **Frontend:** HTML, CSS, JavaScript  
* **Backend:** Python (Flask / Django)  
* **ML Framework:** TensorFlow / Keras  
* **Tools:** Google Colab, VS Code  

---



##  Installation  

1. Clone the repository  
```bash
git clone https://github.com/your-username/skin-disease-prediction.git
```

2. Navigate to the folder  
```bash
cd skin-disease-prediction
```

3. Install dependencies  
```bash
pip install -r requirements.txt
```

4. Run the application  
```bash
python app.py
```

5. Open in browser  
```
http://localhost:5000
```

---

##  Future Enhancements  

* Mobile app integration  
* More accurate deep learning models  
* Real-time camera detection  
* Doctor consultation feature  
* Multi-language support  

---

## Disclaimer  

This system is for **educational and preliminary analysis purposes only**.  
It is **not a replacement for professional medical diagnosis**.  

Always consult a certified dermatologist for medical advice.

