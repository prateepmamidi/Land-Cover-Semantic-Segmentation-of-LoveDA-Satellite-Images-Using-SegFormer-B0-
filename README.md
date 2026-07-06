# Land-Cover-Semantic-Segmentation-of-LoveDA-Satellite-Images-Using-SegFormer-B0-
# Land Cover Semantic Segmentation Using SegFormer-B0 on the LoveDA Dataset

## Important Note

Before running the application, ensure that the **model path** in `app.py` is correctly configured.

If your trained model (`segformer_best.pth`) is located in the same directory as `app.py`, use:

```python
MODEL_PATH = "segformer_best.pth"
```

If the model is stored in another location, update the path accordingly. For Windows systems, either use a raw string or double backslashes to avoid path-related errors.

Example:

```python
MODEL_PATH = r"C:\Users\Username\Desktop\Project\segformer_best.pth"
```

or

```python
MODEL_PATH = "C:\\Users\\Username\\Desktop\\Project\\segformer_best.pth"
```

---

# Project Overview

This project presents a deep learning-based semantic segmentation system for land cover classification using the **SegFormer-B0** architecture trained on the **LoveDA (LoveDA Land Cover Dataset)**. The objective is to automatically classify each pixel of a high-resolution satellite image into its corresponding land cover category, enabling efficient analysis of urban and rural environments.

The model was initialized with pretrained SegFormer-B0 weights and fine-tuned on the LoveDA dataset using a combination of **CrossEntropy Loss** and **Dice Loss**. This combination improves both pixel-wise classification accuracy and segmentation quality by optimizing class prediction as well as region overlap.

To improve training stability and performance, the model was trained using the **AdamW optimizer**, **Cosine Annealing Warm Restarts learning rate scheduler**, and **Automatic Mixed Precision (AMP)**, which reduces GPU memory usage while accelerating training.

The trained model is saved as **`segformer_best.pth`**, representing the checkpoint with the best validation performance.

---

# Model Information

* **Model Architecture:** SegFormer-B0
* **Framework:** PyTorch
* **Dataset:** LoveDA
* **Task:** Semantic Segmentation
* **Input Image Size:** 512 × 512 pixels
* **Number of Classes:** 8

Classes:

* Background
* Building
* Road
* Water
* Barren
* Forest
* Agriculture
* Unknown

---

# Training Configuration

* **Architecture:** SegFormer-B0
* **Optimizer:** AdamW
* **Loss Function:** CrossEntropy Loss + Dice Loss
* **Learning Rate Scheduler:** CosineAnnealingWarmRestarts
* **Mixed Precision Training:** Enabled (AMP)
* **Framework:** PyTorch

---

# Performance

The trained model achieved the following validation performance:

| Metric          | Value      |
| --------------- | ---------- |
| Validation Loss | **1.7551** |
| Dice Score      | **59.16%** |
| Mean IoU        | **49.22%** |
| Pixel Accuracy  | **70.90%** |

---

# Streamlit Application

A Streamlit-based web application has been developed to demonstrate the trained model.

The application allows users to:

* Upload satellite images
* Perform automatic semantic segmentation
* Generate colored segmentation masks
* Visualize overlay images
* Display class-wise land cover percentages
* View graphical statistics
* Download predicted masks
* Download overlay images

Supported image formats include:

* PNG
* JPG
* JPEG
* TIFF

---

# Project Structure

```
Project/
│
├── app.py
├── segformer_best.pth
├── notebook.ipynb
├── requirements.txt
└── README.md
```

---

# Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

or install manually:

```bash
pip install streamlit torch torchvision transformers numpy pandas pillow plotly rasterio
```

---

# Running the Application

Run the following command from the project directory:

```bash
python -m streamlit run app.py
```

The application will launch in your default web browser.

---

# Technologies Used

* Python
* PyTorch
* Transformers (Hugging Face)
* SegFormer-B0
* Streamlit
* NumPy
* Pandas
* Plotly
* Pillow
* Rasterio

---

# Future Improvements

* Sliding-window inference for very large satellite images
* GeoTIFF metadata preservation
* Batch image prediction
* Confidence map visualization
* Cloud deployment using Streamlit Cloud
* Additional support for remote sensing datasets
* Performance optimization for large-scale inference

---

# Conclusion

This project demonstrates an end-to-end workflow for satellite image semantic segmentation, from model training to deployment. By leveraging the SegFormer-B0 architecture and the LoveDA dataset, the system provides accurate land cover classification and an interactive web interface for real-time inference. The developed application serves as a practical tool for researchers and practitioners working in remote sensing, urban planning, environmental monitoring, and geospatial analysis.
