## 📷 Screenshots
> ![ScreenShot](images/Screenshot%202025-09-15%20113712.png)  

# 📘 Calculative Foundation: 

## 📌 Project Overview  
This project demonstrates how Linear Algebra concepts can be practically applied to analyze real-world datasets. Using the students dataset provided, we explore mathematical foundations such as vectors, matrices, decompositions, and dimensionality reduction.  

The workflow covers:  
1. ✅ Representation & manipulation of data using vectors & matrices  
2. ✅ Advanced operations (dot product, cross product, projections, norms)  
3. ✅ Matrix decompositions (LU, SVD)  
4. ✅ Dimensionality reduction (PCA, LDA)  
5. ✅ Eigenvalue–eigenvector interpretation for variance analysis  

---

## 📊 Dataset  
- File: `students_dataset_600.csv`  
- Records: 600 students  
- Features: Multiple academic & performance-based attributes  
- Purpose: To analyze, reduce dimensionality, and classify students into categories such as Above Average vs. Below Average.  
---

## 🔬 Key Operations  

### 1. Vector & Matrix Representation  
- Converted dataset features into vectors & matrices.  
- Performed matrix creation, reshaping, and transformations.  
- Demonstrated row & column spaces and their meaning in data.  

### 2. Advanced Vector Operations  
- Dot Product → measured similarity between student feature vectors.  
- Cross Product → demonstrated for 3D feature subsets.  
- Vector Projection → projected student performance onto benchmark vectors.  
- Norms (L1, L2) → calculated distances and magnitudes for scaling & comparison.  

### 3. Matrix Decompositions  
- LU Decomposition → factored matrices for solving linear equations efficiently.  
- Singular Value Decomposition (SVD) → extracted latent structure from dataset.  
- Interpreted singular values as contribution strength of each component.  

### 4. Dimensionality Reduction  
- Principal Component Analysis (PCA)  
  - Reduced dataset to 2D for visualization.  
  - Interpreted variance explained by each principal component.  
- Linear Discriminant Analysis (LDA)  
  - Classified students into Above Average vs. Below Average groups.  
  - Maximized class separability using eigenvalue-based projections.  

### 5. Eigenvalues & Eigenvectors  
- Calculated eigenvalues to interpret variance in the dataset.  
- Eigenvectors used to determine directions of maximum variance.  
- Connected linear algebra theory with practical dataset insights.  

---

## 📈 Visualizations & Insights  
- Scatter plots of PCA-reduced dimensions.  
- LDA decision boundaries separating student performance classes.  
- Variance explained plots using eigenvalues.  

---

## 🚀 Tech Stack  
- Python 🐍  
- NumPy → Linear algebra operations  
- Pandas → Data manipulation  
- Matplotlib / Seaborn → Visualization  
- Scikit-learn → PCA, LDA, decomposition  

---

## 🧑‍💻 How to Run  
1. Clone the repo / download the files.  
2. Install dependencies:  
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```  
3. Open and run the Jupyter Notebook:  
   ```bash
   jupyter notebook CalculativeFoundation.ipynb
   ```  
4. Load the dataset (`students_dataset_600.csv`) when prompted.  

---

## 📚 Learning Outcomes  
By working through this project, you will:  
- Understand how linear algebra underpins modern data science.  
- See how vectors, matrices, and decompositions apply to real data.  
- Learn to reduce dimensions & classify datasets using PCA & LDA.  
- Connect eigenvalues/eigenvectors with variance explanation.  

---

## 🌟 Future Extensions  
- Apply t-SNE / UMAP for nonlinear dimensionality reduction.  
- Use neural networks to classify students with higher accuracy.  
- Extend dataset with additional student attributes for deeper analysis.  

---

## 👤 Author  
Namya Shah
📌 Exploring the intersection of Mathematics, Machine Learning, and Data Analysis  

---

✨ This project transforms abstract linear algebra concepts into concrete, visual, and practical insights using real-world data.  