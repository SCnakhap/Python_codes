# Python_codes
This is AI subject Assigment 3 at the RMIT University.
This parts includes Part1,2,3,4.

# Machine Learning Assignment (Part 1–4)

| Part | Topic | In a nutshell |
|---|---|---|
| Part 1 | Random splitting and k-fold splitting of data | Split the data into "training" and "test" sets |
| Part 2 | Linear regression | Show the relationship between two numbers with a single line |
| Part 3 | Logistic regression | Predict "malignant" or "benign" from test results |
| Part 4 | Neural network | Tell two types of points apart |

Difficult words are explained in the [Glossary](#Glossary) at the bottom.

---

## Part 1: Random splitting and k-fold splitting of data

### Task
> Write a programme that splits a csv file containing the big heart data, randomly and into folds, once completed, output the lengths of the datasets and folds.

Split the heart disease data randomly and into several groups, then show the number of rows in each.

### What it does
The heart disease data (205 people) is split in two ways: "random splitting" and "k-fold splitting".

1. **Random splitting: split into training and test sets**
   The 205 rows are shuffled at random. 80% (164 rows) become the training set and 20% (41 rows) become the test set.
2. **k-fold splitting (k = 5 this time): split into 5 groups**
   The 205 rows are split into 5 groups of 41 rows each. Five combinations are made, each using one group as the test set and the other four as the training set.

### Result

| Output | Meaning |
|---|---|
| 205 | Total number of rows |
| 164 | Number of rows in the training set |
| 41 | Number of rows in the test set |
| Fold 1–5 | Number of training and test rows in each of the 5 combinations |

---

## Part 2: Linear regression

### Task
> Write a programme that specifies the line of best fit for the fertility rate for workers.
>
> Write code to analyse the relationships between the variables in a dataset between the percentage of female workers and the fertility rate of women.

Look at the relationship between the percentage of women who work and the number of children women have (fertility rate), and draw the straight line that fits best.

### What it does
It uses a method called "linear regression". This method draws the straight line that best fits the data and uses that line to predict numbers.

A single straight line that best fits the 23 pairs of "fertility rate" and "percentage of female workers" is drawn. 60% of the data is used to decide the line, and the remaining 40% is used to check how well the line predicts.

### Result
**Finding:** The higher the fertility rate, the lower the percentage of women who work.

---

## Part 3: Logistic regression

### Task
> Write a programme that can classify a digitized image of a fine needle aspirate (FNA) of a breast mass and determine whether the diagnosis is malignant or benign.
>
> Write code to produce classification graphs and determine the accuracy.

Using test data from a breast lump examined with a thin needle, predict whether it is "malignant (cancer)" or "benign (not cancer)". Show the result in a graph and work out how often the prediction was right (accuracy).

### What it does
It uses a method called "logistic regression". This method calculates from the data which of two groups something is more likely to belong to, and sorts it into one of them.

Using the test data of 569 people (two kinds of numbers), the computer learns a rule for predicting malignant or benign. It then uses that rule on all 569 people and counts how many it got right.

### Result

| Graph mark | Meaning |
|---|---|
| Green triangle ▲ | Malignant |
| Blue square ■ | Benign |
| Yellow line | Decision boundary (left side is judged benign, right side is judged malignant) |

---

## Part 4: Neural network

### Task
> Write a programme that can classify two different type of data points with high accuracy.

Make a programme that tells two types of points apart as accurately as possible.

### What it does
It uses a "neural network", a type of AI that copies how nerves in the human brain work. This time, the simplest form of it, called a "perceptron", is used.

The perceptron tells apart two crescent-shaped groups of points (300 points in total). It learns from 70% of the points and checks whether it can tell the remaining 30% (90 points) apart correctly.

### Result
A perceptron can only separate points with a single straight line. Because the crescent shapes are curved, a straight line will always make a few mistakes. About 2,400 different settings were tried, and the highest accuracy was 93.3%.

### Settings used

| Setting | Value | Meaning |
|---|---|---|
| `custom_split` | 0.7 | Use 70% of the data for training |
| `custom_bias` | 0.5 | Adjusts the starting point of the calculation |
| `custom_learning_rate` | 1 | How much to correct in each learning step |
| `custom_epochs` | 10 | How many times to go through the training data |

---

## Glossary

| Term | Meaning |
|---|---|
| CSV file | A table-like file where numbers and text are separated by commas (,) |
| Training data | Data used to teach the computer a rule |
| Test data | Data used to check whether the learned rule is correct. It is not used for training |
| Random splitting | Shuffling the data at random, then splitting it into training and test sets |
| k-fold splitting | Splitting the data into k groups of the same size. k = 5 this time |
| Fold | Each of the same-sized groups the data is split into |
| Accuracy | How often the prediction was right. 1.0 means all correct, 0.5 means half correct |
| Error (RMSE) | How far, on average, the predictions are from the real values. Smaller is better |
| Line of best fit | The straight line drawn to fit the data as closely as possible |
| Linear regression | A method that fits a straight line to data to predict numbers |
| Logistic regression | A method that calculates a probability to decide which of two groups something belongs to |
| Neural network | A type of AI that copies how nerves in the human brain work |
| Perceptron | The simplest type of AI. It splits points into two groups with a straight line |
| `seed(1)` | A setting that makes random results the same every time |

---

## Note

- Because `seed(1)` is set, the results are the same every time you run the programme.
