# 👕 Fashion MNIST Image Classifier

A deep learning classifier built with TensorFlow and Keras to automatically categorize fashion items into 10 different categories. This project demonstrates fundamental computer vision techniques and neural network architecture for e-commerce applications.

## 📋 Project Overview

This classifier uses a neural network to identify clothing and accessory items from grayscale images. Built using the Fashion MNIST dataset, it achieves high accuracy in categorizing products for online fashion platforms.

## ✨ Features

- **10-Class Classification**: Automatically categorizes fashion items into 10 distinct categories
- **Neural Network Architecture**: Simple yet effective dense neural network
- **Visual Predictions**: Display predictions with confidence scores and bar charts
- **Batch Visualization**: View multiple predictions at once
- **Model Persistence**: Save and load trained models
- **Real-time Inference**: Quick classification of new images

## 🎯 Fashion Categories

The model classifies items into the following 10 categories:

0. **T-shirt/top**
1. **Trouser**
2. **Pullover**
3. **Dress**
4. **Coat**
5. **Sandal**
6. **Shirt**
7. **Sneaker**
8. **Bag**
9. **Ankle boot**

## 🛠️ Tech Stack

- **TensorFlow 2.x**: Deep learning framework
- **Keras**: High-level neural networks API
- **NumPy**: Numerical computations
- **Matplotlib**: Visualization and plotting
- **Python 3.x**: Programming language

## 📊 Model Architecture
```
Input Layer (28×28 grayscale images)
    ↓
Flatten Layer (784 units)
    ↓
Dense Layer (128 units, ReLU activation)
    ↓
Dense Layer (10 units, no activation - logits)
    ↓
Softmax Layer (probability distribution)
```

**Model Details:**
- **Input Shape**: 28×28 pixels (grayscale)
- **Hidden Layer**: 128 neurons with ReLU activation
- **Output Layer**: 10 neurons (one per class)
- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Crossentropy
- **Metrics**: Accuracy

## 📈 Dataset Information

**Fashion MNIST Dataset:**
- **Training Images**: 60,000
- **Test Images**: 10,000
- **Image Size**: 28×28 pixels
- **Color**: Grayscale
- **Pixel Values**: 0-255 (normalized to 0-1)
- **Source**: Built-in Keras dataset

Each image is a 28×28 grayscale image associated with a label from 10 classes.

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.7+
TensorFlow 2.x
NumPy
Matplotlib
```

### Installation

1. **Clone the repository**
```bash
   git clone https://github.com/channabasappa164/Fashion-MNIST-Classifier.git
   cd Fashion-MNIST-Classifier
```

2. **Install dependencies**
```bash
   pip install -r requirements.txt
```

### Usage

#### Running the Classifier

**Open the Jupyter Notebook:**
```bash
jupyter notebook one.ipynb
```

**Or run in Google Colab:**
- Upload `one.ipynb` to Google Colab
- Run all cells sequentially

#### Training the Model

The notebook automatically:
1. Loads the Fashion MNIST dataset
2. Displays sample images
3. Builds the neural network
4. Trains the model
5. Makes predictions on test data
6. Visualizes results

#### Making Predictions
```python
# Load the saved model
model = keras.models.load_model('fashion_mnist_model.keras')

# Prepare your image (28x28 grayscale)
img = your_image_array  # Shape: (28, 28)

# Normalize pixel values
img = img / 255.0

# Make prediction
prediction = model.predict(np.expand_dims(img, 0))
predicted_class = np.argmax(prediction)
confidence = np.max(prediction) * 100

print(f"Predicted: {class_names[predicted_class]} ({confidence:.2f}%)")
```

## 📊 Model Performance

The model achieves high accuracy on the Fashion MNIST test set, correctly identifying most fashion items with confidence scores typically above 80% for clear images.

**Sample Predictions Shown in Notebook:**
- Ankle boot: 90% confidence ✓
- Pullover: 69% confidence ✓
- Trouser: 100% confidence ✓
- Shirt: 88% confidence ✓
- Coat: 98% confidence ✓
- Sandal: 100% confidence ✓
- Sneaker: 100% confidence ✓
- Dress: 99% confidence ✓

## 🎨 Visualizations

The notebook includes several visualization features:

### 1. Sample Training Images
Displays a 5×5 grid of 25 training images with their labels

### 2. Single Prediction Visualization
Shows:
- The test image
- Predicted label with confidence percentage
- True label
- Color coding (blue = correct, red = incorrect)
- Bar chart of prediction probabilities for all 10 classes

### 3. Batch Prediction Grid
Displays 15 test images (5 rows × 3 columns) with:
- Image and prediction on the left
- Probability distribution bar chart on the right
- Color-coded labels for easy verification

## 💾 Model Saving & Loading

**Save the model:**
```python
# Save base model (outputs logits)
model.save('fashion_mnist_model.keras')

# Save probability model (includes Softmax)
probability_model.save('fashion_mnist_prob_model.keras')
```

**Load the model:**
```python
model = keras.models.load_model('fashion_mnist_model.keras')
```

## 🎯 Use Cases

- **E-commerce Platforms**: Automatically categorize product images
- **Inventory Management**: Organize clothing items by type
- **Fashion Apps**: Enable visual search functionality
- **Retail Analytics**: Analyze product mix and trends
- **Educational**: Learn computer vision and neural networks
- **Recommendation Systems**: Suggest similar items based on category

## 🔮 Future Enhancements

- [ ] Add Convolutional Neural Network (CNN) architecture for improved accuracy
- [ ] Implement data augmentation for better generalization
- [ ] Add confusion matrix for detailed performance analysis
- [ ] Create web interface for real-time classification
- [ ] Deploy as REST API
- [ ] Support for color images
- [ ] Fine-tuning with custom fashion datasets
- [ ] Multi-label classification (e.g., "red dress")
- [ ] Transfer learning with pre-trained models

## 📚 Code Structure

### Main Components

**Data Loading:**
```python
fashion_mnist = keras.datasets.fashion_mnist
(train_images, train_labels), (test_images, test_labels) = fashion_mnist.load_data()
```

**Model Definition:**
```python
model = keras.Sequential([
    keras.layers.Flatten(input_shape=(28, 28)),
    keras.layers.Dense(128, activation='relu'),
    keras.layers.Dense(10)
])
```

**Training:**
```python
model.compile(optimizer='adam',
              loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
              metrics=['accuracy'])
model.fit(train_images, train_labels, epochs=10)
```

**Prediction:**
```python
probability_model = tf.keras.Sequential([model, tf.keras.layers.Softmax()])
predictions = probability_model.predict(test_images)
```

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Enhanced model architecture (CNN)
- Additional visualization features
- Performance optimization
- Documentation improvements
- New use case examples

## 📝 License

This project is open source and available for educational purposes.

## 👨‍💻 Author

**Channabasappa V Patil**
- GitHub: [@channabasappa164](https://github.com/channabasappa164)
- LinkedIn: [Channabasappa V Patil](https://linkedin.com/in/channabasappa164)
- Email: channabasappa164@gmail.com
- Phone: +91 7019281964

## 🙏 Acknowledgments

- **Fashion MNIST Dataset**: Zalando Research
- **TensorFlow Team**: For the excellent deep learning framework
- **Keras Team**: For the user-friendly API
- **PES University**: For academic support

## 📚 References

- [Fashion MNIST Dataset](https://github.com/zalandoresearch/fashion-mnist)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Keras Sequential API](https://keras.io/guides/sequential_model/)

---

**Built with ❤️ for the fashion tech industry**

**Note**: This project is designed for educational purposes and demonstrates fundamental computer vision techniques. For production e-commerce applications, consider using more advanced architectures like CNNs or transfer learning.