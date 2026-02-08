## Transfer Learning Project (Cats vs Dogs)

This project was created specifically for a bootcamp activity and to practice my knowledge. It is part of the [Coding The Future BairesDev - Machine Learning Practitioner bootcamp](https://www.dio.me/bootcamp/coding-the-future-baires-dev-machine-learning-practitioner). The main task is to apply Transfer Learning in a Deep Learning network using Python on Google Colab. The original exercise suggests the classic cats vs dogs dataset, but you can replace it with any two classes of your interest (for example: your own photos, family members, or pets). You can also reuse the dataset prepared in the previous project.

### Project goal (bootcamp activity)

Apply the Transfer Learning method in a Deep Learning network using Python in the Colab environment. The dataset can be your own or the cats vs dogs example, and it can be replaced by any two classes you choose. The dataset created in the previous project can be used here.

### Workspace structure

- `00-prepare-dataset.ipynb`: dataset preparation and split
- `01-training-cnn.ipynb`: baseline CNN training from scratch
- `01-training-cnn-history.csv`: training history from the baseline CNN
- `01-training-cnn.keras`: saved baseline CNN model
- `01-training-cnn.weights.h5`: saved baseline CNN weights
- `02-transfer-learning.ipynb`: Transfer Learning experiment
- `02-transfer-learning.keras`: saved Transfer Learning model
- `02-transfer-learning.weights.h5`: saved Transfer Learning weights
- `03-comparing-models.ipynb`: comparison between baseline CNN and Transfer Learning
- `cats-v-dogs/`: curated training/testing split used by the notebooks
- `my-photos/`: personal images to test the models
- `PetImages/`: raw dataset source (cats and dogs)

### Experiments overview

#### 1) Dataset preparation

Notebook: `00-prepare-dataset.ipynb`

What it does:
- Reads raw images from `PetImages/` (or your own folder if you adapt it).
- Cleans invalid or corrupted files.
- Creates a clean train/test split under `cats-v-dogs/`.

Why it matters:
- Consistent preprocessing and a clean split are required for fair comparison across experiments.

#### 2) Baseline CNN (from scratch)

Notebook: `01-training-cnn.ipynb`

What it does:
- Builds a small CNN model from scratch.
- Trains it on the prepared dataset.
- Saves the model and training history.

Outputs:
- `01-training-cnn.keras`
- `01-training-cnn.weights.h5`
- `01-training-cnn-history.csv`

Why it matters:
- Establishes a baseline to compare against Transfer Learning.

#### 3) Transfer Learning

Notebook: `02-transfer-learning.ipynb`

What it does:
- Loads a pre-trained model (feature extractor).
- Freezes the base layers and trains a new classifier head.
- Optionally fine-tunes part of the base model.

Outputs:
- `02-transfer-learning.keras`
- `02-transfer-learning.weights.h5`

Why it matters:
- Shows how Transfer Learning can improve accuracy and convergence with less data.

#### 4) Model comparison

Notebook: `03-comparing-models.ipynb`

What it does:
- Compares metrics and curves between baseline CNN and Transfer Learning.
- Discusses accuracy, loss, and generalization.

Why it matters:
- Highlights the practical benefits of Transfer Learning for small datasets.

### How to run (recommended in Google Colab)

1) Open the notebook you want to run in Colab.
2) Upload the dataset folders (`PetImages/` or run the download cell in the prepare-dataset notebook).
3) Run `00-prepare-dataset.ipynb` first to generate `cats-v-dogs/`.
4) Run `01-training-cnn.ipynb` for the baseline model.
5) Run `02-transfer-learning.ipynb` for the Transfer Learning model.
6) Run `03-comparing-models.ipynb` to compare results.

### How to run locally

1) Install Python 3.10 or 3.11.
2) Create and activate a virtual environment:

```bash
python -m venv .venv
# windows
.venv\Scripts\activate

# linux
source .venv/bin/activate
```

3) Install dependencies:

```bash
pip install -r requirements.txt
```

4) Start Jupyter and open the notebooks:

```bash
jupyter notebook
```

5) Run `00-prepare-dataset.ipynb` first to generate `cats-v-dogs/`.
6) Run the remaining notebooks in order as needed.

Notes:
- The dataset download cell uses `curl`. Windows 10+ includes it by default. If not, install curl or replace the cell with a browser download.
- TensorFlow is CPU-only by default on Windows unless you configure GPU separately.

### Notes and customization

- You can replace the classes (cats/dogs) with any two classes. Update the folder names and any class labels in the notebooks.
- If you use your own photos, ensure the dataset is balanced and labels are correct.
- The project assumes a binary classification setup.

### Results and discussion

The Transfer Learning experiment typically achieves higher accuracy and faster convergence than the baseline CNN, especially when the dataset is small. The comparison notebook summarizes these differences based on the saved training history.

### References

Examples shown in class:
- https://github.com/cunhamaicon/catsxdogs
- https://github.com/lmoroney/mlday-tokyo/blob/master/Lab6-Cats-v-Dogs.ipynb
- https://colab.research.google.com/github/kylemath/ml4a-guides/blob/master/notebooks/transfer-learning.ipynb
- https://www.image-net.org/challenges/LSVRC/
- https://cs231n.github.io/transfer-learning/

Keras documentation and blog:
- https://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html
- https://keras.io/guides/transfer_learning/

Cats vs dogs dataset sources:
- https://www.tensorflow.org/datasets/catalog/cats_vs_dogs?hl=pt
- https://www.microsoft.com/en-us/download/details.aspx?id=54765

Other examples:
- https://medium.com/@venugopal.adep/transfer-learning-with-vgg16-for-image-classification-cats-vs-dogs-bbe0e895045b
- https://github.com/venugopal-adep/deeplearning/blob/main/VGG16_transfer_learning_feature_extraction(data_augmentation).ipynb
