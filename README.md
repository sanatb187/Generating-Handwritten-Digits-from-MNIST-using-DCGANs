# Generating Handwritten Digits from MNIST using DCGANs ✍️🔢

This project implements a **Deep Convolutional Generative Adversarial Network (DCGAN)** to generate synthetic handwritten digits that resemble those from the MNIST dataset. The DCGAN consists of a generator that learns to create realistic digits from noise, and a discriminator that learns to distinguish real from fake images.

---

## 🧠 What’s Inside

The notebook performs the following steps:

- Loads and normalizes the MNIST dataset
- Defines the **Generator** and **Discriminator** using convolutional layers
- Sets up a training loop using **PyTorch**
- Logs loss curves and visualizes generated digit samples
- Evaluates performance visually during training epochs

---

## 🛠️ Dependencies

Install the required Python packages with:

```bash
pip install torch torchvision matplotlib numpy
```

---

## 📈 Results

The model gradually learns to generate increasingly realistic MNIST-style digits over training epochs. Generator and discriminator losses are logged for training diagnostics.

---

## 📬 Contact

If you want to build on this or apply GANs to other image datasets, feel free to open a PR or issue.

---

## 📝 License

This project is licensed under the MIT License.
