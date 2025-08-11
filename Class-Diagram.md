<img width="1206" height="632" alt="image" src="https://github.com/user-attachments/assets/3d46837e-c7e3-4438-af1d-baed363677a5" />

The class diagram above shows the daltoolbox organization into classes. Which describes a few core features: the transformation, the classification, the regression and the clustering.

### Classification
Classification models are used to assign labels to observations. They are initialized with task-specific parameters and trained using the fit() function, which takes a matrix of features (X_train) and a vector of class labels (y_train). After training, predictions on new data can be made using predict().


``` r
model <- fit(knn_classifier(k = 3), X_train, y_train)
predictions <- predict(model, X_test)
```

In this case, the label attribute inside the classification model defines the name of the column in the dataset that contains the class label to be predicted.

### Regression

Regression models estimate a continuous value based on input features. Like classifiers, they are also trained using fit() and applied using predict(). The training function expects the input features (X_train) and a vector of target values (y_train).

```r
model <- fit(linear_regression(), X_train, y_train)
predictions <- predict(model, X_test)
```

The target attribute in regression models specifies the column in the dataset that contains the numeric variable to be predicted.

### Clustering

Clustering models group similar observations in unlabeled data. These models are initialized with parameters such as the number of clusters (k) and trained with fit() using only the feature matrix. The clustering result is produced using predict() or cluster().

``` r
model <- fit(kmeans_clustering(k = 3), data)
clusters <- predict(model, data)
```

Clustering models extend the Clusterer class, and include implementations like kmeans_clustering, pam_clustering, and dbscan_clustering.

### Core Architecture Overview
The internal architecture of DAL Toolbox is composed of modular components designed for extensibility:

##### DAL: Core abstract class that defines the structure of any pipeline component. It provides:

- fit(d: Data): DAL: Trains the model or prepares the transformation.

- action(d: Data): Data: Applies the model logic to input data.

##### Tune: Special class extending DAL, responsible for parameter tuning. It includes:

- range: Range: Defines the hyperparameter search space.

- Can be linked to both Transform and Learner objects.

##### Transform: Encapsulates preprocessing logic, such as normalization or scaling.

- transform(d: Data): Data: Applies the transformation.

- inverse_transform(d: Data): Data: Reverts the transformation.

- attribute: String, indicating which column is transformed.

##### Learner: Abstract class for any trainable model.

- evaluate(R: Data, E: Data): Eval: Compares real vs. predicted outputs.

##### Predictor: Used for supervised tasks.

- predict(d: Data): Data

- Subtypes:

    - Regression → for continuous values. Has target: String.

    - Classification → for categorical values. Has label: String.

##### Clusterer: Used for unsupervised learning.

- cluster(d: Data): Data

- Includes models like:

    - kmeans_clustering

    - pam_clustering

    - dbscan_clustering