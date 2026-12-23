# COVID X-ray classifier

A desktop app that looks at a chest X-ray and says COVID or normal. Built for the Introduction to Machine Learning course (CS419) at IIT Bombay.

This is a course project, not a medical tool.

## How it works

```mermaid
flowchart LR
  Browse["Browse<br/>pick an X-ray"] --> Resize["Resize<br/>to 128 x 128"]
  Resize --> Net["Network<br/>five convolution layers"]
  Net --> Answer["COVID<br/>or normal"]
  Train["Training button"] --> Learn["Learn from the<br/>training folder"]
  Learn --> Save["Save model.json<br/>and model.h5"]
  Save --> Net
```

The window has three buttons: **Browse Image**, **Classify** and **Training**. If new X-rays are added to the training folder, the model can be retrained without leaving the app.

## What I tried

- Added layers one at a time and stopped at five, to avoid overfitting.
- Compared the Adam and SGD optimisers. Adam did better.
- Changed the learning rate, which made little difference.

The test set is small: 50 images, 25 of each kind. The [project report](Project%20report-CS419.pdf) says 23 of 25 were classified as COVID and gives no separate figure for the normal ones.

## Run it

```bash
pip install PyQt5 tensorflow keras numpy pillow
python main.py
```

The dataset and the trained model are not in this repository. Set the two dataset folders in `trainingFunction` inside `main.py`, then press **Training** once before using **Classify**. The code uses the 2022 Keras API (`fit_generator`), so it needs an older Keras version.
