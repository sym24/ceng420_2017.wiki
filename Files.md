# Overview
This page goes over the files in the repository, as there are many. Look here if you want to know the important ones.
# Classes
These files are the foundation upon which this project was built. These are important.
## Cards and Hands
These are the structures that we use to refer to the hands and cards read from CSV.
* [card.py](../blob/master/card.py) -> Card class
* [hand.py](../blob/master/hand.py) -> Hand class
## Genetic Algorithm
These are the classes that handle the bulk of our algorithm.
* [condition.py](../blob/master/condition.py) -> Condition base class, as well as all derived classes containing the actual conditions
* [gene.py](../blob/master/gene.py) -> Gene class
* [chromosome.py](../blob/master/chromosome.py) -> Chromosome class
* [population.py](../blob/master/population.py) -> Population class (contains your typical GA functions)
# Scripts
These files are all the important scripts for this project.
## Training Rule-Based Classifiers
Here lists all scripts that will run learning code. None of the scripts require any input to run (except for prompts)
* [importCSV.py](../blob/master/importCSV.py) -> Original file for running the code. Will train a single population, where all classes are trained simultaneously.
* [multi_populace.py](../blob/master/multi_populace.py) -> Not very important. Tried to train classes independently, but it was not successful.
* [one_vs_all.py](../blob/master/one_vs_all.py) -> Successful trainer. Trains chromosomes in one vs all format.
## Classifying Test Data
The script(s) in this section will classify test data. It requires no input, but requires that classifier.py has a function called classify.
* [classify_test_data.py](../blob/master/classify_test_data.py) -> Classifies test data using generated rules in [classifier.py](../blob/master/classifier.py)
* [classify_test_data_with_genes.py](../blob/master/classify_test_data_with_genes.py) -> Classifies test data, and tells you what genes were used for each classification. Result **can't** be submitted to Kaggle.
## Code Generation
To generate the code, we use jinja2 templating. Here are all the files related to that.
* [classifier.py](../blob/master/classifier.py) -> Generated file containing the best-trained chromosome. This file can't be run directly.
* [classifier_template.py](../blob/master/templates/classifier_template.py) -> Template for python script [classifier.py](../blob/master/classifier.py). This file can't be run directly.
* [codegen_test.py](../blob/master/codegen_test.py) -> Used to test the code generation. Can be run, needs no inputs. Generates a file [classifier_test.py](../blob/master/classifier_test.py)
## Perfect Classifier for Labelling Test Set
These scripts are used to determine the errors in our genetic rule-based classifier, by labelling the test set.
* [ClassifyHands.m](../blob/master/ClassifyHands.m) -> Takes the input file 'test.csv,' and iterates through the hands, determining the class of each hand. The output file 'output.csv,' contains the ID and determined class of each hand. Note that the ID was changed manually in Excel before submission (to test accuracy), as Kaggle does not accept the scientific notation used by MATLAB.
* [Check.m](../blob/master/Check.m) -> Takes two input matrices; 'GeneticOut,' and 'MLOut,' and compares them, creating a matrix of mislabelled hands ('specific_error').
## Miscellaneous
Files containing miscellaneous functions.
* [classify_hands.py](../blob/master/classify_hands.py) -> Originally just for classifying hands using the [classifier.py](../blob/master/classifier.py), but then extended to finding the distribution of the data in the training set, as well as for reading the [classifier.py](../blob/master/classifier.py) script into a Chromosome class.