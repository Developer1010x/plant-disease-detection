# 🌿 Plant Disease Classification with ResNet50

[![IEEE Xplore: CSITSS 2024](https://img.shields.io/badge/IEEE_Xplore-CSITSS_2024-00629B)](https://doi.org/10.1109/csitss64042.2024.10816835) ![Python: 3](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![TensorFlow: ResNet50](https://img.shields.io/badge/TensorFlow-ResNet50-FF6F00?logo=tensorflow&logoColor=white) [![License: MIT](https://img.shields.io/badge/License-MIT-2EA44F)](LICENSE)

Leaf-image disease classification with a **ResNet50** transfer-learning model, plus a desktop GUI and a small text chatbot that returns information about some of the diseases.

---

## 📄 Paper

> Abhishek R, Aditya S, **S Prajwall Narayana** and Suma B, "An Empirical Study of ResNet50 Hyperparameter Tuning for Plant Disease Classification," *IEEE CSITSS 2024*. [doi:10.1109/csitss64042.2024.10816835](https://doi.org/10.1109/csitss64042.2024.10816835)

This repository holds the code that accompanies the paper.

---

## 📌 Key Features

- 📷 **Leaf image classification** into 43 classes (diseased and healthy) with ResNet50
- 🖥️ **Desktop GUI** (Tkinter) for picking a leaf image
- 🤖 **Chatbot** with replies for 10 diseases, scraped from UC IPM and TNAU web pages

---

## 📊 Model Overview

As run in `freshplant.ipynb`:

- **Architecture**: ResNet50 (ImageNet weights, frozen) → global average pooling → flatten → Dense 128 (ReLU) → batch normalisation → Dense 64 (ReLU) → batch normalisation → Dense 43 (softmax)
- **Training data**: 79,591 images in 43 classes, five of them blackgram
- **Augmentation**: shear, zoom, width and height shift (no flips in the training generator)
- **Training settings**: Adam, categorical cross-entropy, batch size 32, up to 30 epochs of 200 steps, early stopping on validation accuracy (patience 7)

The notebook has no Otsu thresholding or Gaussian blur step. `gui.py` computes an Otsu mask but does not use the result, so the model receives the resized, unmasked image.

---

## 📚 Datasets

The notebook reads a folder named `New Plant Diseases Dataset(Augmented)` with 38 PlantVillage-style classes and five blackgram classes. The authors credit PlantVillage and a blackgram dataset (BLPD). The data is not in this repository.

---

## 🔬 Results

Accuracy on the notebook's validation split (20,072 images, 43 classes):

| Weights | Validation accuracy |
|---|---|
| Best epoch (12), saved as a checkpoint | 95.84% |
| Final epoch (19, early stop), saved as `.h5` | 95.06% |

This split was also used for early stopping and checkpoint selection, and the notebook reports no evaluation on a separate test set. The split's folders are also modified by the notebook (extra augmented images for one class, deletions to cap the blackgram classes).

---

## 📂 Project Structure

```text
freshplant.ipynb   Image model: data preparation, training, validation (Google Colab)
gui.py             Tkinter GUI: image classification and chat
web.py             Scrapes disease pages and writes intents.json
train.py           Trains the chatbot's intent classifier and writes data.pth
model.py           Chatbot network (small PyTorch classifier, not ResNet50)
chat.py            Chatbot replies, imported by gui.py
nltk_utils.py      Tokenising, stemming and bag-of-words helpers
requirements.txt   Python dependencies (unpinned)
docs/              Requirements and design notes
```

---

## 🚀 Getting Started

### 🔧 Requirements

Python 3 with Tkinter. Install the dependencies and the NLTK tokeniser data:

```bash
pip install -r requirements.txt
python -m nltk.downloader punkt_tab
```

### 🏁 Setup and Run

Run these from the repository root:

```bash
# 1. Scrape the disease pages and write intents.json (needs internet access)
python web.py

# 2. Train the chatbot (writes data.pth)
python train.py

# 3. Launch the GUI
python gui.py
```

The trained image model is not in this repository. `gui.py` loads it from `reseven.h5` in the current folder; the notebook saves its model as `resnetcantgetbetter.h5`, so rename that file. Without it the window still opens and you can chat, but image upload reports an error.

In the GUI, click **Upload Leaf** to classify a leaf image. The predicted class name is then sent to the chatbot. You can also type a disease name.

The chatbot's information is limited:

- It covers only 10 diseases, so a prediction outside that list (including a healthy leaf) gets either a request to re-phrase or, possibly, text about a different disease.
- `web.py` cuts several pages off at a chosen heading, so replies may not include management advice. Do not treat them as treatment guidance.

### 📓 Notebook

`freshplant.ipynb` was written for Google Colab with a GPU. It unzips `plant.zip` from Google Drive, which is not included here, and its drive-mount cell has to be run before the unzip cell. It also uses pandas and Matplotlib, which are not in `requirements.txt`. Its output was produced with Python 3.10 and an HDF5 (`.h5`) model file.

---

## Documentation

- [Requirements](docs/REQUIREMENTS.md)
- [Design](docs/DESIGN.md)

---

## 📌 Future Scope

- Real-time mobile or web deployment
- Multilingual chatbot responses
- Integration with soil and environment data
- Expansion to more plant species

---

## 📄 Licence

[MIT License](LICENSE)

---

## 👨‍🔬 Authors

- Abhishek R
- Aditya S
- S Prajwall Narayana
- Dr. Suma B

(RV College of Engineering, Bengaluru)

---

## 📬 Contact

📧 For collaborations: abhishekr.cs21@rvce.edu.in

---

Built by **S. Prajwall Narayana** · [Portfolio](https://sprajwallnarayana.vercel.app) · [GitHub](https://github.com/Developer1010x)
