Of course! Here is the updated `Contribution Guide` with all your requested changes.

The key modifications are:
*   Added `scipy` to the installation command.
*   Renamed the scripts to `train_model.py` and `test_model.py`.
*   Added a new, clear step for downloading and structuring the dataset **before** training.
*   Emphasized the correct order of operations.

---

# Contribution Guide

Welcome! We're excited to have you contribute. Here’s a step-by-step guide to get the project set up and running on your local machine.

## 1️⃣ Fork and Clone the Repository

1.  **Fork** this repository on GitHub.
2.  **Clone** your forked repository to your local machine:

    ```bash
    git clone <your-forked-repo-url>
    cd <repo-folder>
    ```

## 2️⃣ Create a Python Virtual Environment

It's best practice to work in a virtual environment. Open a terminal in the project folder and run:

```bash
python -m venv venv
```

Activate the environment:

*   **On Windows:**
    ```bash
    venv\Scripts\activate
*  **On macOS / Linux:**
    ```bash
    source venv/bin/activate
    ```

## 3️⃣ Install Required Libraries

With your virtual environment activated, install all the necessary dependencies with a single command:

```bash
pip install tensorflow flask flask-babel opencv-python matplotlib scipy
```

> ⚠️ Note: Libraries like `numpy` and `werkzeug` are usually installed automatically as dependencies.

## 4️⃣ Download and Set Up the Dataset

Before you can train the model, you must download the dataset and place it in the correct folder structure.

1.  **Download the dataset ZIP files:**
    *   [**Train Zip**](https://drive.google.com/file/d/1oUbvcYsj4cKbeSTVbizR-p_mToBralFH/view?usp=drive_link)
    *   [**Val Zip**](https://drive.google.com/file/d/1-k6XOZZcV5HjZOHTM0G-o32sbRn6v5Vn/view?usp=drive_link)

2.  **Create the folder structure:** In the root directory of the project, create a new folder named `dataset`. Inside it, create `train` and `val` folders. Your structure should look like this:

    ```
    <repo-folder>/
    ├── dataset/
    │   ├── train/
    │   └── val/
    ├── app.py
    └── ... (other files)
    ```

3.  **Unzip the files:**
    *   Extract the contents of `Train Zip` into the `dataset/train` folder.
    *   Extract the contents of `Val Zip` into the `dataset/val` folder.

## 5️⃣ Train the Model (First-Time Setup Only)

Now that the dataset is in place, you can train the Convolutional Neural Network (CNN). This is a **mandatory step** for the first-time setup if you don't have the model file.

```bash
python train_model.py
```

This script will:
*   Load the images from the `dataset` folder.
*   Train the CNN model.
*   Save the trained model as `pearl_millet_ergot_model.h5` in the root directory.

> If you already have the `pearl_millet_ergot_model.h5` file, you can skip this step.

## 6️⃣ Test the Model (Optional)

To verify that the model is working correctly, you can run a quick test.

```bash
python test_model.py
```

> **Note:** Make sure you have a `test.jpg` image in the root folder for the script to use. The output will classify the image as either `Diseased: Ergot` or `Healthy`.

## 7️⃣ Run the Flask App

You are now ready to run the web application! Start the Flask server:

```bash
python app.py
```

The terminal should display the following message:
```
* Running on http://127.0.0.1:5000 (Press CTRL+C to quit)
```

## 8️⃣ Open in Your Browser

Navigate to the following URL in your web browser:

👉 [http://127.0.0.1:5000](http://127.0.0.1:5000)

You will see the application's homepage. From there, you can navigate to the `/identify` page to upload an image and see the model in action