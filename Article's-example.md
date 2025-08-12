# End-to-End Rain Prediction (KNN → Tuned RF) with Daltoolbox
First, we prepared the data by creating a new column that served as a flag to indicate whether it rained or not. The snippet below demonstrates how this process was implemented:

```r
# Create 'rain' variable as the target factor
df
df$rain <- ifelse(df2$p01i > 0, "Yes", "No")
df$rain <- as.factor(df2$rain)
```
After creating the `rain` target variable, we selected the meteorological variables to be used as predictors and removed any rows containing `NA` values:
```r
# Select the columns with meteorological variables
X <- df[, c("tmpf", "dwpf", "relh", "drct", "sknt", "skyc2")]

# Response variable
y <- df$chuva

# Remove rows with NA
data <- na.omit(cbind(X, rain = y))
X <- data[, -ncol(data)]
y <- data$rain

```
We then combined the predictors (`X`) and the target (`y`) into a single data frame and defined the target variable levels:
```r
# Combine X and y into a single data frame
df_model <- cbind(X, chuva = y)

# Define the levels of the target variable
slevels <- levels(df_model$chuva)
```
# KNN model
With the levels defined, we created the KNN model and split the dataset into training (70%) and testing (30%) sets using Daltoolbox methods. The first model, KNN, did not apply any preprocessing.
```r
# Create the KNN model
model <- cla_knn("rain", slevels = slevels, k = 1)

# Split the data into random training and testing samples
set.seed(1)
sr <- sample_random()
sr <- train_test(sr, df_model)
train <- sr$train
test <- sr$test
```

We trained and tested the model, printing the metrics after each step to compare performance:
```r
# Train the model
model <- fit(model, train)
train_prediction <- predict(model, train)

train_predictand <- adjust_class_label(train[,"rain"])
train_eval <- evaluate(model, train_predictand, train_prediction)
print(train_eval$metrics)

# Test
test_prediction <- predict(model, test)
test_predictand <- adjust_class_label(test[,"rain"])
test_eval <- evaluate(model, test_predictand, test_prediction)
print(test_eval$metrics)

test_eval <- evaluate(model, test_predictand, test_prediction, ref=2)
print(test_eval$metrics)
```

# Tuned Random Forest (Final Model)

After several iterations, the best-performing model was a tuned Random Forest. Unlike KNN, this model included preprocessing, where we normalized the numerical columns using Daltoolbox:
```r
# Apply normalization
norm <- minmax()
norm <- fit(norm, df_norm[numeric_cols])
df_norm[numeric_cols] <- transform(norm, df_norm[numeric_cols])
```
Following the same preprocessing and variable selection steps as before, we created and tuned the Random Forest model:
```r
# Creation of the Random Forest (RF) model
model_rf <- cla_rf("rain", slevels = slevels)

# Tuning of the RF hyperparameters
tune <- cla_tune(model_rf)
ranges <- list(mtry=1:3, ntree=as.integer(c(5*(1:5), 50+12.5*(0:4))))
```
Finally, we trained the tuned model and evaluated its performance on both training and testing sets:
```r
# Fit on the training set with tuning ranges
model <- fit(tune, train, ranges)

# Evaluation on the training set
train_prediction <- predict(model, train)
train_predictand <- adjust_class_label(train[,"rain"])
train_eval <- evaluate(model, train_predictand, train_prediction)
cat("\n--- Tuned RF Metrics (Training) ---\n")
print(train_eval$metrics)

# Evaluation on the test set
test_prediction <- predict(model, test)
test_predictand <- adjust_class_label(test[,"rain"])
test_eval <- evaluate(model, test_predictand, test_prediction)
cat("\n--- Tuned RF Metrics (Test) ---\n")
print(test_eval$metrics)
```