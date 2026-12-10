# Requirements

These requirements were written from the existing code, so they describe what the project does now.

## Purpose

Classify a photograph of a leaf as one of 43 plant and condition classes, and show text about some of the diseases. The code accompanies the paper cited in the [README](../README.md).

## Users

The code does not name its users. The assumed users are:

- students and researchers reproducing or extending the model;
- someone trying the desktop demonstration with a leaf image.

## Functional requirements

| ID | The system shall | Where in the code |
|---|---|---|
| F1 | Train a 43-class ResNet50 transfer-learning classifier and save it | `freshplant.ipynb` |
| F2 | Report validation accuracy during training | `freshplant.ipynb` (`model_main.fit`) |
| F3 | Let the user pick a leaf image and show the predicted class | `gui.py` (`_on_upload`, `predict_disease`) |
| F4 | Build chatbot intents from UC IPM and TNAU pages | `web.py` |
| F5 | Train an intent classifier from those intents | `train.py`, `model.py`, `nltk_utils.py` |
| F6 | Answer a typed message, or ask for it to be re-phrased when confidence is 0.75 or lower | `chat.py` (`get_response`) |
| F7 | Send the predicted class name to the chatbot | `gui.py` (`_on_upload`) |
| F8 | Report a missing or unloadable image model without closing | `gui.py` (`load_model`, `ChatApplication.__init__`, `_on_upload`) |

## Non-functional requirements

There are no automated tests; every check is manual.

| ID | Requirement | How it is checked | Current state |
|---|---|---|---|
| N1 | Model accuracy is stated with the data it was measured on | Read the output of the `fit` cell in the notebook | Best 95.84%, final 95.06%, on the validation split; no separate test set |
| N2 | The GUI and chatbot make no network requests of their own | Review `gui.py`, `chat.py` and `nltk_utils.py` | Met by review; only `web.py` makes requests |
| N3 | The chatbot runs with or without a GPU | Review the device selection in `chat.py` and `train.py` | Met by review |
| N4 | GUI class names are in the same order as the model's outputs | Compare `CLASSES` in `gui.py` with the sorted class folder names in the notebook | Met for all 43 |
| N5 | The environment can be reproduced | Inspect `requirements.txt` for versions | Not met: versions are not pinned |

## Environment

- Python 3 with Tkinter; packages in `requirements.txt`; NLTK `punkt_tab` data.
- Internet access to run `web.py` and to install the above.
- Training: Google Colab with a GPU, `plant.zip` on Google Drive, pandas and Matplotlib.
- Files not in the repository: `plant.zip`, `reseven.h5`, `intents.json`, `data.pth`.

## Out of scope

- Web or mobile interface.
- Languages other than English.
- Diagnosis or treatment advice that can be relied on without an expert.
- Leaves or diseases outside the 43 classes: the classifier always picks one of them.
