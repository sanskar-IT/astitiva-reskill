TB-Scout: AI-Powered Tuberculosis Screening 🫁
Hi there! Welcome to TB-Scout.

I built this project because I wanted to see if I could get a standard computer vision model (ResNet50) to reliably detect Tuberculosis (TB) in chest X-rays. Medical diagnosis is hard, but triage doesn't have to be. The goal here is to build a screening tool that can say, "Hey, this X-ray looks suspicious," or "This one looks normal."

🧐 What is this?
It's a PyTorch-based image classifier. Specifically, I'm using Transfer Learning.

Instead of training a neural network from scratch (which takes forever and requires millions of images), I took ResNet50—a model that's already really good at recognizing objects like cats, dogs, and cars—and "retrained" its brain to look for lung opacities associated with TB.

The Tech Stack
Framework: PyTorch (because dynamic graphs are life).

Model: ResNet50 (pretrained on ImageNet).

Data Prep: Pandas & Scikit-Learn for splitting the data.

Visualization: Matplotlib & Seaborn (for those nice loss curves).

📂 The Data
I used the Shenzhen and Montgomery TB datasets (sourced via Kaggle).

Input: 224x224 RGB Chest X-rays.

Labels: Binary (0 = Normal, 1 = Tuberculosis).

Note: The code currently points to a specific Kaggle input directory (/chest-x-ray-lungs-segmentation/). If you run this locally, you'll need to update the base_path variable to point to your actual image folder.

🚀 How to Run It
Grab the data: You'll need the TB chest X-ray dataset.

Install dependencies:

Bash

pip install torch torchvision pandas numpy scikit-learn matplotlib seaborn
Fire up the Notebook: Run ResNet50 for TB detection.ipynb.

What happens when you run it?
It loads the metadata and file paths.

It splits the data (80% training, 20% validation).

It downloads the pretrained ResNet50 weights.

It trains for 20 epochs, checking accuracy along the way.

It saves the model with the best validation accuracy as a .pth file.

📊 Results (So Far)
In my runs, the model usually converges pretty quickly. By Epoch 10, training accuracy hits near 99% (it overfits a bit), and validation accuracy hovers around 85-90%.

Current Limitation: I noticed I haven't added data augmentation (flipping/rotating images) to the training loop yet. Adding that is #1 on my to-do list to stop the model from memorizing the training images.

🔮 Future Plans
[ ] Add Data Augmentation: This is critical for generalization.

[ ] Fix the Loss Function: I'm using CrossEntropyLoss but I also have a Softmax in the model forward pass. It works, but it's technically double-softmaxing. Need to clean that up.

[ ] Deployment: Wrap this in a simple Streamlit app so you can just drag-and-drop an X-ray.

Feel free to fork this, break it, and fix it. If you have any questions, open an issue!
