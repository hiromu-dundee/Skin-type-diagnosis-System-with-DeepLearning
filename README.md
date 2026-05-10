# Skin-type-diagnosis-System-with-DeepLearning

# Skin Type, Sensitivity, and Skincare Ingredient Diagnosis AI

This repository provides an AI-based solution for diagnosing **skin type**, **skin sensitivity**, and **recommended skincare ingredients**.  
By simply entering basic user skin information, the model classifies the user's skin type and suggests suitable skincare ingredients.

## 🔍 Features

- 🧴 **Skin Type Diagnosis**: Normal, Oily, Dry, Combination
- 🌿 **Sensitive Skin Detection**: Sensitive(TRUE) or Non-sensitive(FALSE)
- 💡 **Skincare Ingredient Recommendation**: Personalized suggestions for ingredients to include in your skincare routine

## 📁 Project Structure

| File Name         | Description                                                  |
|------------------|--------------------------------------------------------------|
| `final_skin.ipynb` | Jupyter Notebook for model training and skin diagnosis      |
| `sample.csv`   | Dataset containing labels for skin types and recommended ingredients |

## 📜 CSV file samples
```bash
image_path,skin_type,ingredients,sensitive

YourImagePath,normal,"Hyaluronic Acid, Ceramide",FALSE

YourImagePath,dry,"Ceramide, Hyaluronic Acid, Glycerin",TRUE

YourImagePath,oily,"Glycyrrhizic Acid Dipotassium Salt, Vitamin C derivative",FALSE
```

## ⚙️ How to Use

1. Clone this repository:

    ```bash
    git clone https://github.com/your-username/skin-diagnosis-ai.git
    cd skin-diagnosis-ai
    ```

2. Install required libraries:

    ```bash
    pip install pandas scikit-learn numpy
    ```

3. Launch the notebook:

    ```bash
    jupyter notebook final_skin.ipynb
    ```

4. Follow the instructions in the notebook to input user data and run the diagnosis.

## ⚠️ Disclaimer

- This model is based on sample data and should not be used as a substitute for professional dermatological advice.
- The output is intended for educational and informational purposes only.

## 🚀 Future Improvements

- Deploy as a web app using Streamlit or Gradio
- Expand diagnosis to include issues like hyperpigmentation, pores, and dullness
- Improve model accuracy with more diverse training data
