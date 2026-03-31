# 🩺 Automated Kidney Condition Classification from CT Images

## 📌 Overview

This project aims to develop a **deep learning–based system to classify kidney conditions from CT images**. The system explores multiple neural network architectures, including **CNN, ResNet, and U-Net**, to identify and analyze kidney abnormalities such as **stones, cysts, tumors, and normal cases**. The project also lays the groundwork for **segmentation-based volumetric analysis** and a **web interface** for clinical visualization.

---

## 🎯 Objectives

* Automate the classification of kidney conditions from CT scans
* Compare different deep learning models (CNN, ResNet, U-Net)
* Perform kidney/lesion segmentation for volume estimation
* Build a scalable pipeline suitable for real-world clinical use

---

## 🧠 Models Used

* **CNN (Baseline):** Used as a simple benchmark for image classification
* **ResNet:** Transfer learning–based model for robust feature extraction and classification

---

## 🖼️ Dataset

* CT images of kidneys (axial slices)
* Classes include: *Normal, Kidney Stone, Cyst, Tumor* (extendable)
* Initial experiments performed on a **subset of the dataset** for pipeline validation

> ⚠️ Dataset is not included in this repository due to privacy and licensing constraints.

---

## ⚙️ Preprocessing Steps

* Image resizing and normalization
* Intensity scaling suitable for CT images
* Data augmentation (rotation, flipping, zooming)
* Dataset split into training and testing sets

---

## 📊 Current Progress

* ✅ Data preprocessing completed
* ✅ ResNet model trained on a small subset of data
* 📈 Achieved high preliminary accuracy (~99%) on sample data
* 🔄 Ongoing work on full dataset training and segmentation

---

## 🧮 Volume Estimation (Planned)

* U-Net generates segmentation masks for lesions
* Volume computed using pixel count, pixel spacing, and slice thickness
* Enables quantitative analysis for clinical decision support

---

## 🌐 Web Interface (Planned)

* Upload CT images or scan folders
* Visualize predictions and segmentation overlays
* Display class label, confidence score, and lesion volume
* Download results as a report

---

## 🛠️ Tech Stack

* **Language:** Python
* **Deep Learning:** TensorFlow / Keras / PyTorch
* **Image Processing:** OpenCV, NumPy
* **Visualization & Web:** Flask / FastAPI (planned)

---

## 🚀 Future Work

* Integrate U-Net for segmentation and volumetric analysis
* Improve generalization using multi-center data
* Deploy the model using a web-based interface
* Add explainability methods (Grad-CAM, overlays)

---



## 📄 License

This project is intended for **academic and research purposes only**.

---

## 🙌 Acknowledgements

* Public medical imaging datasets
* Open-source deep learning frameworks
* Academic guidance and peer support

---

⭐ *If you find this project useful, feel free to star the repository!*
