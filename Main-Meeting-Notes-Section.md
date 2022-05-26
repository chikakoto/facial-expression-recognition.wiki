## 05/23/2022 - 05/25/2022
### Daily status meetings


## 05/21/2022
### Final report
The team started writing the paper <br>
Chikako created an outline of the final report and assigned individual responsibilities<br>
Also outlined individual next steps necessary to be completed <br>

## 05/17/2022
### Meeting after the presentation for final report

1. We know which feature extraction methods work best so we can focus on those and drop the rest (we can mentioned that we tried them if we need more substance for the paper but I do see a point in a claim that if 15 out of 20 things we tried didn’t work, we don’t have to go about them all at length). If I had to choose I pick the following:
    
    a. Standardization (I’d get rid of the original dataset and normalization)
    
    b. PCA

    c. HOG

    d. Fisherface

    e. Get rid of bag of features

2. For each ML SVM // KNN // SGD // RF

    a. Find out based parameter by GridSearch
 
    b. Use the parameter to compare

        - Validation Accuracy, visualization - confusion matrix

        - Performance matrix, visualization - bar chart?

        - Classification Report

    c. Do evaluation for best result dataset

        - Grid search to find best Hyper tuning 

        - K-fold cross validation 
        
        - Learning curve 

        - Validation curve 

3. Unify evaluation
4. CNN

## 05/17/2022
Meeting before the presentation to organize


## 05/16/2022
### Meeting for presentation 

* To add to the presentation

    a. bar charts (Change tables to bar charts)

    b. confusion matrices

    c. precision/recall

## 05/10/2022
### After the class 

### Next Steps:

Chikako: Make balance data (increase disgust), Feature transformations (Akaze, fisher vector), SVM, KNN

Ivan: CNN, Activation map

Rabuil: Feature transformation (HoG), Random Forest, SGB


## 05/07/2022

### Status of each member

Chikako: working on Feature engineering SIFT and SURF

Rabiul: working on Random forest and HoG

Ivan: working on TensorFlow, KNN


## 05/05/2022
<ul>
  <li>Defined the file structure for the main branch:</li>

naming convention: 1.0_initials_name_of_the_file
  <ul>
    <li>1.0_data_loading (cleaning, EDA, the last step is export into csv or numpy) – Use the results of the first step to test algorithms in steps 3-8 </li>
    <li>2.0_feature_engineering</li>
    <li>3.0_PCA</li>
    <li>4.0_SVM</li>
    <li>5.0_KNN</li>
    <li>6.0_random_forest</li>
    <li>7.0_TensorFlow</li>
    <li>8.0_neuron_activation (which neurons are firing?)</li>
    <li>9.0_final_script.py (for model testing)</li>
  </ul>
</ul>

### Next Steps:
Complete 01_data_loading notebook by 10am Friday 5/6/2022
Chikako: working on feature extraction and SVM
Rabiul: TensorFlow, random_forest
Ivan: TensorFlow, KNN



## 05/01/2022
### Status of each member

Chikako: was able to run a Tensorflow example with the test dataset

Rabiul: I’ve successfully executed my deep learning model in google colab, however my model is overfitting. I need to do more research on 
this. Also, spend some time understanding the deep learning model end to end

Ivan: successfully installed TensorFlow locally ([link1](https://www.youtube.com/watch?v=4nY5lDBXdOg), [link2](https://developer.apple.com/metal/tensorflow-plugin/)). Achieved 63-65% validation accuracy with 60 epochs on a full dataset.

### Next Steps: 
  1. Finalize data preprocessing
  2. Data cleaning
  3. Normalization
  4. Export to CSV for ease of use in the future
  5. Implement GridSearchCV on SVM, KNN, and  Random Forest
  6. Convolutional Neural Network with TensorFlow
  7. Experiment with image transformation/augmentation steps
  8. Experiment with different model parameters
  9. Test a larger number of epochs during a model fit


## 04/30/2022
### Status of each member

Chikako: tried a Tensorflow example code run on CoLab but fail to run the whole dataset 

Rabiul: data visualization plus struggling to execute deep learning models. 

Ivan: Struggling with the local installation of TensorFlow

### Next Steps:
Finalize implementation of TensorFlow both locally and using Google Colab.

Build and fit a test model.



## 04/29/2022
### Status of each member

Chikako: ran PCA on the dataset but the result didn’t look correct 

Rabiul: imported and transform the data 

Ivan: Completed data preprocessing. Working on TensorFlow

### Next Steps: 
Install TensorFlow

