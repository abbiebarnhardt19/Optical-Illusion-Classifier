# Can a neural network see the hidden elephant?

A class project for CSC5015 exploring how training data shapes what an image classifier "sees" in an optical illusion.

The test image is a drawing of trees, huts and birds whose arrangement also forms an elephant. People can read it either way. This project asks which reading a neural network picks, and whether giving models different "personalities", through different training images, changes the answer.

## Approach

Each model is a binary image classifier built with transfer learning on MobileNetV2 (pretrained on ImageNet):

1. Train a new classification head with the base network frozen.
2. Fine-tune the upper layers at a lower learning rate.
3. Show the model the illusion: original, color-inverted and rotated 180°.
4. Use Grad-CAM heatmaps to see which parts of the image drove the decision.

## Models

| Folder | Compares |
|---|---|
| `Elephant-Village` | Elephants vs. village scenery |
| `Elephants-Water Bottles` | Elephants vs. an unrelated object |
| `Village-Water Bottles` | Village scenery vs. an unrelated object |
| `Caring-Water Bottles` | "Caring" (families, parents and children) vs. an unrelated object |
| `Social-Water Bottles` | "Social" (crowds and parties) vs. an unrelated object |
| `Caring-Social` | "Caring" vs. "social" |

In the caring models, the class labeled `Elephant` holds the caring images. In the social models, the class labeled `Village` holds the crowd images.

## Selected results

Share of repeated runs in which each reading was chosen:

| Model | Reading | Original | Inverted | Rotated |
|---|---|---|---|---|
| Elephant vs. village | Elephant | 1/50 | 5/50 | 1/50 |
| Caring vs. social | Social | 37/50 | 44/50 | 35/50 |
| Caring vs. water bottle | Caring | 8/21 | 10/25 | 2/20 |

- The elephant-vs-village model almost always saw the village.
- Between the two "personalities", the social reading won in all three versions of the image.
- Changing the orientation or colors changed how often each reading was chosen.

These come from a single illusion and small training sets, so they are observations about these models rather than general conclusions.

## Tech stack

Python, TensorFlow/Keras, NumPy, Matplotlib and Jupyter Notebook.

## Repository layout

- Each experiment folder has a notebook and its training data. Most also have recorded results.
- `Test Images/` holds the illusion, its variants and single-object check images.
- `Archive/` holds an earlier elephant vs. water bottle dataset of photographs.

## Running it

```
pip install tensorflow numpy matplotlib pillow jupyter
```

Open a notebook from inside its experiment folder, since it uses relative paths, and run the cells in order.

## Data

Images were collected from online sources for coursework and remain the property of their creators.

## Author

Abigail Barnhardt
