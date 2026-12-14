Silkworm Disease Classification using MobileNetV2
This project trains an image-classification model to identify five silkworm image classes using MobileNetV2 transfer learning. The accompanying Jupyter notebook is designed to run in Google Colab.
Classes
The notebook is configured for these five classes:
- Healthy
- Pebrine
- Flacherie
- Overlap
- Grasserie
The dataset folder in the notebook uses grasserie in lowercase. Make sure the folder names in your ZIP match the class folders expected by the notebook (class-name capitalization may matter).

Model details
Item	Configuration
Architecture	MobileNetV2
Transfer learning	ImageNet pretrained weights
Input	224 × 224 RGB image
Batch size	32
Loss	Categorical cross-entropy
Optimizer	Adam
Training	Classification-head training followed by fine-tuning
Fine-tuning	Last 30 MobileNetV2 layers; Batch Normalization layers remain frozen
Data augmentation	Rotation, width/height shift, zoom and horizontal flip


The notebook retains the dataset's existing Train / Val / Test split. The test set is used for final evaluation.
Repository contents
- Silkworm_Disease_Training_MobileNetV2-5.ipynb — end-to-end training, evaluation, export and single-image prediction workflow.
- README.md — project overview and instructions.
Requirements
The notebook installs the main Python dependencies in its first setup cell:
- TensorFlow
- scikit-learn
- Matplotlib
- Seaborn
It also uses NumPy and, in the evaluation-metrics section, pandas.

A Google Colab runtime is recommended. A GPU can speed up training, but the notebook checks available hardware and can also run without one (more slowly).
Dataset setup
1. Place the dataset archive in your Google Drive with the filename:
   Mendeley_silkworm dataset splitting.zip
2. Keep the archive's class folders and existing Train, Val and Test subfolders intact.
3. Open the notebook in Google Colab.
4. Run the cells in order. The notebook mounts Google Drive, extracts the ZIP to /content/silkworm_extracted, and searches for the expected split folders.
The notebook expects the five class directories to correspond to Healthy, Pebrine, Flacherie, Overlap and grasserie.
How to run
1. Open Silkworm_Disease_Training_MobileNetV2-5.ipynb in Google Colab.
2. Select a runtime (GPU recommended, if available).
3. Run the notebook from top to bottom.
4. Allow TensorFlow to download MobileNetV2 ImageNet weights when prompted by the first model-building run.
5. Review the training curves, test metrics, classification report and confusion matrix.
6. Run the prediction cell and upload an RGB silkworm image to test the trained model.
7. Run the final download cell to download the deployment files.
Training workflow
1. Install and import libraries.
2. Mount Google Drive and extract the dataset archive.
3. Locate and validate the Train / Val / Test folders.
4. Load images at 224 × 224 and preprocess them with MobileNetV2 preprocessing.
5. Build a MobileNetV2 model with a new classification head.
6. Train the classification head.
7. Fine-tune the last MobileNetV2 layers.
8. Plot training and validation accuracy/loss.
9. Evaluate on the held-out test set and display a classification report and confusion matrix.
10. Save the Keras model and class labels.
11. Convert the model to TensorFlow Lite.
12. Predict the class of a newly uploaded image.
13. Download the deployment files.
Generated files
The notebook saves these files in the Colab runtime:
File	Description
silkworm_disease_model.keras	Trained Keras model
silkworm_disease_model.tflite	TensorFlow Lite model for deployment
class_labels.json	Class names in the model's output-index order
best_silkworm_head.keras	Best checkpoint from classification-head training
best_silkworm_finetuned.keras	Best checkpoint from fine-tuning


The final download cell downloads the .tflite model, .keras model and class_labels.json.
Inference and hardware integration
For each input image:
1. Load it as an RGB image.
2. Resize it to 224 × 224.
3. Convert pixel values using MobileNetV2 preprocessing: (pixel / 127.5) - 1.
4. Pass the image to the model.
5. Interpret the five output values as class probabilities and map the highest-probability index using class_labels.json.
The notebook's example prediction function uses a confidence threshold of 0.60. Below this threshold it prints an uncertainty warning and recommends manual inspection.
Sensor integration note
This notebook's classifier uses images only. DHT11 temperature/humidity, LDR and soil/moisture sensor readings are not model inputs and are not used to produce the image-classification result. Any hardware integration for those sensors must handle them separately.
Evaluation and responsible use
- Use validation data for model selection and tuning.
- Keep the test set held out for final evaluation; do not tune hyperparameters against it.
- Review per-class precision, recall and F1-score, not only overall accuracy.
- Test with images from the actual deployment camera, lighting conditions and capture distances.
- A model prediction or confidence score is not a confirmed diagnosis. Uncertain or consequential cases should be checked by a qualified person.
Notes
- The notebook writes its generated files under /content, which is temporary Colab runtime storage. Download the files before the runtime is reset.
- Ensure the dataset archive path and filename in the notebook match your Google Drive.
- No accuracy result is stated here because the README does not assume a particular training run or dataset outcome.
