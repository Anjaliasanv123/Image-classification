# Flower Image Classification

Predicts the flower in a photo: daisy, dandelion, rose, sunflower or tulip.

## Approach
Transfer learning with MobileNetV2 (pretrained on ImageNet). The base is
frozen and only a new classification layer is trained.

## Results
- Validation accuracy: 87.3% after 5 epochs
- 80/20 train and validation split on the TensorFlow flowers dataset

## Tech stack
Python, TensorFlow/Keras, Google Colab

## How to run
Open `flower_classification.ipynb` in Colab, select a T4 GPU,
run the cells in order and upload a flower photo.

## Limitations
- Knows only 5 flower types; any other photo is forced into one of them
- One sunflower photo was predicted as dandelion with 89.9% confidence,
  so high confidence does not guarantee a correct answer

  ## Test images
| Image | Prediction | Confidence |
|---|---|---|
| sunflower1.jpg | sunflowers | 99% |

Sample photos are in the `test_images` folder.
