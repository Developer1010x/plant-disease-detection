# Design

## Flow

```mermaid
flowchart LR
    subgraph Training
        D["Leaf images (plant.zip)"] --> N["freshplant.ipynb"]
        W["UC IPM and TNAU pages"] --> S["web.py"]
        S --> I["intents.json"]
        I --> T["train.py"]
        T --> P["data.pth"]
    end
    N -- "saved model, renamed by hand" --> H["reseven.h5"]
    U["User"] -- "leaf image" --> G["gui.py"]
    H --> G
    G -- "class name or typed message" --> C["chat.py"]
    I --> C
    P --> C
    C -- "reply" --> G
```

## Module responsibilities

| Module | Responsibility |
|---|---|
| `freshplant.ipynb` | Prepare data, train and validate the image model, save it |
| `gui.py` | Window, image loading and classification, class names |
| `web.py` | Scrape disease text and write `intents.json`, including greetings |
| `train.py` | Train the intent classifier and save weights, vocabulary and tags |
| `model.py` | `NeuralNet`: three linear layers with ReLU between them |
| `chat.py` | Load the classifier at import and map a message to a reply |
| `nltk_utils.py` | Tokenise, stem and build bag-of-words vectors |

## Main decisions and trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Frozen ImageNet ResNet50 with a new dense head | Only about 0.27 million of 23.9 million parameters are trained | The backbone is not adapted to leaf images |
| `preprocess_input` built into the model | `gui.py` can pass raw pixel values | Saved model depends on how the Keras version stores that operation |
| Separate bag-of-words intent classifier | Small and trained locally | Ignores word order; can match an unknown disease to the wrong intent |
| Predicted class name passed to the chatbot as a message | No mapping table to maintain | Only 10 diseases have intents, and their tags do not all match the class names |
| Replies scraped when `web.py` is run | No third-party text stored in the repository | Depends on the pages keeping their layout |
| Model and generated files kept out of Git | Small repository | Setup needs a separately obtained `reseven.h5` |

## Known gaps

- `gui.py` computes an Otsu mask and discards it; the notebook has no such step.
- `gui.py` adds a softmax layer to a model that already ends in softmax. The predicted class is unaffected.
- The notebook saves the final-epoch model, not the best checkpoint.
- `ReduceLROnPlateau` has `min_lr=0.001`, the Adam default, so the learning rate cannot fall.
