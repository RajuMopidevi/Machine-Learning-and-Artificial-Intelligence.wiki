# 1. MLOps : Prerequisite
## 1. Introduction to DevOps
 - How will you deploy your model into production? 
 - How will you make your model scalable? 
 - Even if you deploy your model, your model’s performance might decay owing to the constantly evolving nature of data
 - Automatic training might be required due to situations like a change in user behaviour due to geography, time, etc
### 1. Module Introduction
 - companies are becoming more agile and adaptive to incorporating customer needs as it helps in increasing revenue
 - **DevOps** helps in becoming quicker or more agile in shipping features in a software product in an iterative manner.
 - To have an agile movement of ML models from development/ experimentation environment to production, MLOps builds on some of the existing principles of DevOps
### 2. Session Overview
 - A development team creates the code, which is tested by the testing team, deployed and maintained by the operations team
### 3. Case Studies - Leading to DevOps
 - how can companies such as YouTube and Amazon make frequent releases with zero downtime?
 - Earlier, only the development team used to be more agile, but today, both the development team and the operations team have become agile with a common vision of creating better-quality software
 - In terms of adding new functionality to an existing application, what are the challenges faced by any MNC?
    - Compatibility issues with different devices like phones, tablets, etc.
    - Maintaining the end user experience.
    - Roll back to the previous version if the application fails.
    - Any added feature should be compatible with devices such as mobile phones, laptops, etc. Apart from this, a feature should be adequately tested to ensure it does not fail; otherwise, it affects the end user experience. The application should also be able to return to the previous version if it stops working during updation or addition of any new feature.
 - After going through the given case studies on Amazon and YouTube, it can be concluded that both Amazon and YouTube have implemented DevOps practices to their core, which has helped them scale their system (in the case of Amazon, how it has evolved after its migration to the cloud) and deploy new features and updates with zero downtime experience to the end users.
### 4. Understanding DevOps with a Case Study
 - DevOps can be defined as a culture or a philosophy that aims to enhance the collaboration between the development team (Dev) and the operations team (Ops), resulting in the creation of better-quality software. 
 - DevOps cycle
   - **Plan**: In this phase, teams identify the business requirements, have discussions, collect end users’ feedback and create a project road map. They also use project management tools such as the Kanban board
   - **Code**: In this phase, the developers who might be in different geographical locations write the code.
   - **Build**: In this phase, developers push their code to source code repositories such as GitHub after ensuring that it is running as expected. 
   - **Test**: In this phase, the feature being developed is tested thoroughly against different test use cases. 
   - **Release**: In this phase, the entire engineering team works on scheduling releases and creating release packages(encapsulating all the external libraries and dependencies required by an application).
   - **deploy**: In this phase, the release package is deployed into the production environment where it is accessible to end users. 
   - **operate**: In this phase, the engineering team manages the provisioning and configuring of the infrastructure.
   - **monitor**: In this phase, different performance metrics such as the number of requests, the server response time among others are monitored.
### 5. DevOps Principles
 - Whenever an organisation starts implementing DevOps practices, they look for the following fundamental key principles
  - Collaboration
    - DevOps increases collaboration among different teams working on a feature. The development and operation teams work together, share continuous feedback and communicate throughout the entire development cycle. Therefore, high-quality products are created.
  - Customer-centricity
    - Customer-centricity focuses on developing a product while keeping customers in mind. It aims at meeting the ever-changing demands of customers and has short feedback loops to gather maximum feedback from users for future improvements. 
  - Continuous Improvement
    - DevOps supports rapid deployment and continuous feedback, the application developed keeps continuously improving.
  - Automation
    - whenever a developer pushes the code, build and test steps are triggered automatically
 - In DevOps, development takes place in shorter time sprints; teams collect continuous feedback from end users and make improvements in the future
 - customer demands continuously change, and teams deploy their code very frequently; therefore, manually checking for errors, creating packages, deploying a feature, etc. can be done in an automated fashion such that whenever a developer pushes the code, build and test steps are triggered automatically. If the software passes all the tests, it gets deployed into production. Alternatively, if the code fails, developers are notified immediately so that they can check the failed build
 - The advantage of this approach is that developers can focus on writing code rather than worrying about other steps. 
### 6. Software Versioning and Environments
 - With each new release, bug fix or some modification in the existing code, an unique number is assigned to the newer releases. This process of maintaining different versions of a particular software is called software versioning
 - ![img](https://i.imgur.com/slH79ZC.png)
 - This method of representing versions of software using three numbers is called **semantic versioning**, which follows the structure of Major.Minor.Patch
   - **Major(X)**: The leftmost integer is incremented only when some major change takes place such as an architectural change. If the major version is incremented, then the minor and the patch versions are set to 0.
   - **Minor(Y)**: The centre most integer is incremental only when a minor change takes place such as adding a new feature. If the minor version is incremented, then the patch version is set to 0.
   - **Patch(Z)**: The rightmost integer is incremented in case any bug or issue is fixed. 
 - Different environments used in software development
   - **Development Environment** : Used by Dev team for feature preview and Collaboration. No Client data used.
   - **Testing environment** :  Used by project team for testing the feature with test data. No Client data used.
   - **Staging environment** : A staging environment is similar to a production environment. It helps us understand how an application will work when it goes into an actual production environment. In the staging environment, a sample group of users use the application and provide feedback. Limited customer data will be used.
   - **Production environment**: Used by customers with full live data.
## 2. Clean Coding Principles
### 1. Session Overview
 - How can one ensure that the code being written has a good quality score in terms of design ?
   - Developers should follow certain clean coding principles whenever they write code. These principles ensure that the code is written to develop applications that follow the standard practices and are easy to maintain
### 2. Introduction to Clean Coding Principles
 - Martin Fowler once said, “Any fool can write code that a computer can understand. Good programmers write code that humans can understand”
 - Writing clean code serves as a foundation for the entire project in the long run similar to a building with a strong foundation so that it lasts long
 - without following any standard principles of code writing, then the code will work initially but can create trouble in the long run because of the following reasons:
   - Suppose in the absence of the developer who initially worked on the code, a new developer works on it. For the new developer to be able to fix bugs or work on the same code, that is, be productive, will take a lot of time because the code would be very complex and difficult for them to understand.
   - With each cycle (sprint), testing becomes very difficult, and the cost of adding a new feature increases. For example, adding a simple trivial feature also takes a lot of time.
   - A lot of design issues may be associated with the code such as tightly coupled components, scaling, reusability, improper variables and class names.
   - a messy code base is very hard to manage with time and can even result in application downtime
   - in the worst cases, an organisation might also need to start everything from scratch
 - a code should always be concise and efficient
 - clean coding principles
   - **Meaningful naming convention**: The name of the variable should always be descriptive and highlight its purpose.
   - **Code modularisation**: This refers to the principle of organising code into functions so that the function can be then reused, and the code looks concise and readable. It is also known as the ‘do not repeat yourself’ (DRY) principle.
   - **Code optimisation**: Code optimisation deals with the runtime execution and memory utilisation aspects of a program.
   - **Code documentation**: Code documentation ensures that the code is well-documented and highlights the details of each aspect of the code such as function arguments, return types and description.
   - **Code linting**: Code linting is the process of checking whether the guidelines associated with the programming language are followed. For example, Python follows the guidelines described in PEP8(Python Enhancement Proposal).
### 3. Code Refactoring in Python
 - Often, development teams compromise the quality of the code to release a feature quickly in the market and to meet customer demands. They are able to accomplish their task and gain their customers’ trust but with some trade-off with the quality. This is called ‘**technical debt**’ and needs to be handled by the organisation in the future to maintain the code in the long run. If technical debts continue accumulating, ultimately adding any new feature could ultimately become almost impossible.
 1. ****Using list comprehensions****
   - This is one of the most elegant or Pythonic ways of creating a list based on existing lists. The code written in this way is concise, clean and easy to read. 
   - Note: Every list comprehension can be written using a for loop, but every loop cannot be written using list comprehension. The basic syntax of list comprehension looks like this.
   - [<expression> <for item in list> <if conditional>]
   - Note: Similar to a list, you can also have dictionary comprehensions and set comprehensions.
 2. **Assignment using tuple unpacking**:  
   - Unlike declaring and initialising each variable on a separate line, Python supports a more idiomatic way to achieve this.
```python
   name, profession, age = 'Steve', 'engineer', 30
``` 
 3. **Use of any and all functions**: You can also use any and all, two built-in Python functions for refactoring your code. any function checks the passed iterable(list, tuple etc) and returns true if any of the elements or the given condition for any element is true.

| old code                  | new code                                                         |
|---------------------------|------------------------------------------------------------------|
|<pre> for value in num_list: <br/>&emsp; if value % 2 == 0: <br/>&emsp;&emsp;&emsp; is_even_present = True <br/>&emsp;&emsp;&emsp; break </pre> | ` is_even_present = any(value % 2 == 0 for value in num_list) `  |
 4. **Using lambda functions**: Lambda functions can be also used for code refactoring in Python. Often, a function has a single expression. In such cases, a simple anonymous (unnamed) function called lambda function can be defined. The general syntax of lambda functions is as follows.
   lambda <argument_list>: expression

| old code                  | new code                                                         |
|---------------------------|------------------------------------------------------------------|
|<pre> def get_greater_number(num_1, num_2): <br/> if num_1 > num_2: <br/>&emsp;&emsp;return num_1 <br/>&emsp;return num_2 </pre> | ` get_greater_number = lambda num_1, num_2: num_1 if num_1 > num_2 else num_2  `  |
### 4. Code Optimisation
 - code optimisation can improve either the code execution time or memory utilisation or both.
 - A developer can optimise the execution time of their code in multiple ways. 
  - Use list comprehensions in place of for loops
  - Use built-in functions such as sum, map and reduce wherever possible. These functions are already defined in C and are optimise
  - Local variables should be preferred instead of global variables because of security vulnerabilities associated with global variables.
  - Using a 'for loop', you can delete elements using the functions list.pop() or list.remove() in the original list instead of creating a new one
    - list comprehensions makes the code fast, but the flaw is that they create a new list in every case
  - using an array is not suitable because values are stored in a contiguous fashion, and it may be possible that such a high amount of contiguous memory is not available. Therefore, linked lists are helpful in such cases. However, searching for elements is slow in the case of a linked list compared with an array. Therefore, there is always some trade-off between choosing an array and a linked list in terms of memory utilisation. 
  - it became necessary for the company to optimise its code in terms of execution time and memory issues.
### 5. Code Documentation and Listing
 - “Code is read much more often than it is written.” 
 - if we have given our variables, classes and functions meaningful and descriptive names, then it becomes easy to understand code. 
 - as the size of the code base increases, it gets difficult to manage because to understand what a particular code does, you will not read your code again from scratch(beginning). This is where the code documentation serves its purpose
 - A docstring is always placed at the beginning of the function or class. It also gets stored in the __doc__attribute of the object.
```python
def return_neighbors(input_list, pos):
    """Returns the neighbors of a given index in a list.

        Parameters:
            input_list (list): Any basic list.
            pos (int): Position of an item in some_list.

        Returns:
            neighbors (list): A list of the elements besides the index in some_list.
        Sample usage some_list = [8,7,"car","banana",10]
          
    """

    neighbors = [] # creating an empty list
    #checking the boundary cases
    if pos - 1 >= 0:
        neighbors.append(input_list[pos-1])
    if pos < len(input_list):
        neighbors.append(input_list[pos+1])

    return neighbors
```
 - **docstring** described the complete behaviour of the function. The docstring contained the name of the function; argument details; return types; and, lastly, sample usage examples. Along with it, a few more inline comments were added.
 - The general syntax of writing a docstring is between 'triple single inverted commas' or 'triple-double inverted commas'
 - the docstring for any class, function, etc., needs to be present immediately after the name of the class and functions
 - This docstring is stored in the __doc__ attribute of the object, which can be accessed by **object_name.__doc__**
 - **help(function_name)** will also print the docstring of the function or the object passed as an argument
 - In Python, comments improve readability and indicate how the code works, whereas docstrings indicate what the code does. It provides us with a description of functions, methods or classes. Docstrings can be thought of as a special type of multiline strings or comments placed just the function or class heading in the definition block
 - Multiline comments can be given anywhere in the program, but docstrings can only be at the top of a function or a class
 - **Linters** are tools that check your code and try to find inconsistencies or improper code constructs. A few of the famous Python linters are pycodestyle, pylint, etc. The code writing guidelines that need to be followed include  indentation, whitespace, blank line, etc., whenever you are writing code in Python.
  - Pylint
  - Flake8
  - Mypy
  - pycodestyle(pep8)
  - Prospector
  - Pyjama
 - various problems associated  with unclean code
  - difficult to review or understand
  - hard to test
  - prone to bugs and errors
### 6. Practice Questions
 - **Code Modularisation**
```python
# Code_1
array = [12, 22, 33, 44, 55, 46]
value = 46

for var in array:
    if var > value:
        print(var)
        break
    else:
        continue
else:
    print('No value greater than given {} found'.format(value))
    
# Code_2
array = [12, 32, 43, 32, 64, 75, 32]
value = 332

for var in array:
    if var > value:
        print(var)
        break
    else:
        continue
else:
    print('No value greater than given {} found'.format(value))
```
 - **Solution**:
```python
def get_greater_value(array, value):
    for var in array:
        if var > value:
            print(var)
            break
        else:
            continue
    else:
        print('No value greater than given {} found'.format(value))

# Post defining function we can resuse it for multiple arrays and value
get_greater_value([12, 22, 33, 44, 55, 46], 46) 
get_greater_value([12, 32, 43, 32, 64, 75, 32], 332)
```
 - **Code Refactoring**
```python
rows = 2
columns = 3
main_list = []
temp_list = []

for i in range(rows):
    for j in range(columns):
        temp_list.append(int(input()))
    main_list.append(temp_list)
    temp_list = []
```
 - **Solution**
```python
# The solution can be converted to a single line

main_list = [[int(input()) for i in range(columns)] for j in range(rows)] 

'''
Here, in the above line of code, we are creating the inner list by taking
 elements as the input, i.e., int(input()), and then appending this list 
 as an element to the outer list. This will result in the creation of a 
 2D array.
'''
```
 - **Code Documentation**
```python
def bar_chart(feature):
    survived = train[train['Survived']==1][feature].value_counts()
    dead = train[train['Survived']==0][feature].value_counts()
    df = pd.DataFrame([survived,dead])
    df.index = ['Survived','Dead']
    df.plot(kind='bar',stacked=True, figsize=(10,5))
```
 - **Solution**:
```python
#Created a function to replace the above code

def bar_chart(feature):
    ''' Plots a graph on the basis of feature passed as an input

        Parameters:
            feature(string): Represents the particular column of the
                             Data set 'titanic.csv' on the basis of which
                             graph is plotted

        Returns:
            None
    '''
    survived = train[train['Survived']==1][feature].value_counts()
    dead = train[train['Survived']==0][feature].value_counts()
    df = pd.DataFrame([survived,dead])
    df.index = ['Survived','Dead']
    df.plot(kind='bar',stacked=True, figsize=(10,5))

'''
Multi Line Comment:
To access the docstring of a particular object, you can use the help 
function. For eg: 
help(bar_chart)
'''
```
## 3. Understanding Unit Testing
### 1. Session Overview
 - Software testing is the process of confirming and validating whether a piece of software or application is error-free. This also includes checking if all technical specifications established during its design and development have been executed well or not and that it effectively and efficiently satisfies user requirements while handling all ‘fringe’ cases.
 - Program testing attempts to not only identify flaws in a software/ code but also to identify ways to increase the software's performance and usability.
### 2. Case Studies - Software Testing
 -  Software testing is an important step that must be performed in any software development process before the software is moved to production. It ensures that the software is efficient, reliable and serves the functional requirements expected by the client
 - Airbus A400M crash that happened near Seville. This incident took place in the year 2015. In this incident, three out of four engines stopped working due to software vulnerability, resulting in the death of 4 out of 6 crew employees
 - Y2K bug refers to the potential computer error associated with the formatting and storage of calendar data, especially dates. Many computer programs written from the 1960s to the 1980s used to store dates only with the last two digits, excluding the first two digits.
 - in the year 2022, when Microsoft exchange servers stopped sending emails due to a bug in its anti-malware scanning engine. The issue was due to the limit in the date value that can be stored by the int32 variable. An int32 date variable can store a date with a maximum value of 2,147,483,647, while the dates in 2022 have a minimum value of 2,201,010,001.
 - Testing helps us find bugs at an early stage of development and reduce development costs, as developers do not have to spend their time working on the same feature repeatedly. It also helps improve performance, resulting in a better end-user experience.
### 3. Different Types of Software Testing
 - ![img](https://i.imgur.com/GxjcDyD.png)
 - Testing strategies can be broadly classified into functional and non-functional.
 - **Functional Testing**
   - **Unit Testing**: This is performed by developers in the development environment for checking the functionality of individual (the smallest) features or functionalities. Unit tests are often automated tests that are created and executed by software engineers to ensure that a unit—a piece of an application—meets design requirements and functions as intended. One can create thorough tests for large applications by first writing tests for the smallest testable parts and then for the compound interaction between them.
   - **Integration testing**: This testing is performed to check whether different features work properly when used as a combined entity. This takes place in the testing environment. The integration testing stage in software testing involves combining and evaluating various software modules simultaneously. Usually, it follows unit testing. Unit-tested modules are used as inputs for integration testing, which aggregates them into larger ‘chunks’, runs tests on those chunks and then outputs the integrated system.
   - **Acceptance testing**: This generally involves testing user needs, requirements and business procedures to see if a system satisfies the acceptance criteria. Here, a small group of end users use the application and give their feedback as to whether the application is working as expected or not. This testing takes place in the staging environment.
   - **Regression testing**: This testing is done to ensure that any new feature added or modifications made do not introduce any new or old bug in the existing application. This testing takes place in the testing environment. Re-running functional and non-functional tests as part of regression testing verifies that previously designed and tested software continues to function properly after a recent change.
 - **Non-Functional testing**
   - **Performance testing**:  This can be further classified into two types
     - **Load testing**: This is done to ensure that the application works well with the workload expected in real life. Suppose the expected workload for the Netflix website is 1 million concurrent users. In this case, we would do load tests for different geographical locations, session times, etc., and try to check if the application is performing well in terms of response time
     - **Stress testing**: This is done to find the breaking point of the application. Here, we provide a higher workload in comparison to the real-life expected workload. Using stress testing helps us ensure that the application works well under unexpected workloads, check if the system saves the data before crashing or not, etc. To read more about load and stress testing, refer to the given link
   - **Usability testing**: This testing is done to understand how easy and user-friendly the application is to use. It takes place in the staging environment. 
### 4. Unit Testing with Pytest
 - Pytest can be used to write both simple as well as complex test cases.
### 5. Best Practices for Testing
 - **Working with Test Driven Development(TDD)**: In TDD, test cases are written first before the development of the feature starts. In TDD, developers write code only when the automated tests fail. It also has certain benefits, such as fewer bugs and easier coder refactoring.
 - **Performing regression testings**: Whenever any new feature is introduced or updates are made, it should not break the stability or introduce any bug in the existing code base. So, regression tests are done to ensure that any changes made do not impact the stability of the code.
 - **Integrating tests with CI/CD**: This helps in automating test cases. For example, when any code is pushed into a remote repository, automated test cases are triggered to be executed and prepare the test report. Automating tests with CI/CD helps in reducing manual errors. 
 - **Maximum test coverage**: You should write all types of test cases to cover the maximum. For example, writing test cases that cover both the expected and unexpected scenarios helps us cover the maximum.
### 6. Session Summary
## 4. Exception Handling and Logging
### 1. Session Overview
 - Exception handling is the process of dealing with exceptional conditions that occur during runtime so that the program/ software does not crash and continues to run. 
   - insufficient memory for running the program
   - database connectivity problems
   - invalid input entered by the user
### 2. Exception Handling in Python
 - python is a runtime language (interpreter-based and uses no compiler), exception handling becomes a must
 - In an interpreter-based language, the instructions are converted into machine code and executed one after another
 - in compile time (or compiler-based) language, the entire source code is first converted into machine code and then executed all at once.
 - In compiler-based languages, since all the code is first converted to machine language before execution, a lot of errors get identified at the compile stage, which is not the case in interpreter-based languages like Python For example, C++, java, etc
 - In Python, you write your code in the 'try' block and, if some exceptions occur, then execute the code inside the 'except' block.
    - **try**: In the try block, you write the code for the task to be performed, where errors can occur during runtime. 
    - **except**: In the except block, you write the set of tasks that need to be performed in case any exception occurs.
    - **else**: The code written in the else block is executed only when no exception occurs. In simple terms, either the except or the else block will be executed.
    - **finally**: The code written in the ‘finally’ block will always be executed, irrespective of whether any exception occurs or not.
 - he general syntax to define an exception handler is as follows:
    except <Handler_type> as <object_name>
     - Handler_type is the type of exception you want to handle.
     - object_name is the variable in which you want to store the exception object to access it later
 - advantages of exception handling:
    - Helps in handling runtime errors so that the application does not go down and continues to run
    - Separates the error-prone code from the main logic, making it easier to manage
    - Helps in grouping errors based on different exception blocks
### 3. Logging in Python
 - In real-world scenarios, you need to keep track of every small issue or bug that occurs in the application
 - There are many advanced logging tools available in the market, like ELK Stack, Datadog, etc. Python also has inbuilt support for logging
 - There are five different levels of logging in python, with each having a different level of severity. These are as follows:
   - **debug**: This level is used when you are diagnosing some problems. The severity level for debug is 10. It is useful when you are debugging your software to ensure that everything is running fine.
   - **info**: This level is basically used to inform you that some specific event has occurred, like your application entered in a certain state, etc. In simple words, it gives you a confirmation that everything is working fine. The severity level for info is 20.
   - **warning**: This level indicates that something unexpected has happened or some problem is going to arise in the future. However, the application is still working. For example, recalling the Netflix example, suppose if, all of a sudden, the number of users on the Netflix platform has increased, which is continuously affecting the response time for a specific feature. Then, it comes under the warning level. The severity level for warning is 30.
   - **error**: This level indicates that some of the features or functionalities are not working and need to be fixed. The severity level for error is 40. For example, suppose at Netflix, the ‘double thumbs feature’, which was recently added, is not working properly and also affecting other features.
   - **critical**: This level indicates that some serious error has occurred that needs to be checked as soon as possible. For example, suppose at Netflix, a problem with some feature froze or pulled down the entire website. The severity level for critical is highest, that is, 50.
 - **basicConfig** : This function is basically used to configure some initial level settings before your logger object can start logging messages. The command that the instructor typed is as follows:
   logging.basicConfig(filename="code_exec.log", format='%(asctime)s %(message)s', filemode='a')
   - **filename**: By default, all the log messages are printed on the terminal/ console. But if you want them to be saved in a file, you can specify it here.
   - **format**: This parameter is used to specify the structure of the log message. For example, in the given case, %(asctime)s is used for date and time, and %(message)s is used for the actual message that needs to be logged. You can find the complete list of formats available [here](https://docs.python.org/3/library/logging.html) in the LogRecord attributes section.
   - **filemode**: This parameter is used to specify the mode in which you want to open the file. For example, in the given example, ‘a’ stands for the append mode.
 - If you do not create any logger object, then, by default, the root logger is used as the logger. 
 - logger.setLevel(logging.DEBUG)
### 4. Practice Questions
### 5. Session Summary
## 5. Convert Notebooks to Scripts
### 1. Session Overview
 - describing the problem statement
 - identify and implement a solution
 - ensure that our code is production-ready
### 2. Understanding Problem Statement
 - Performed initial Exploratory Data Analysis to understand the different columns and their distribution
 - Cleaned the data
   - Null values: No null values present in the data
   - Duplicates: Dropped duplicate values form the data
 - One hot encoded the categorical features
 - Performed outlier analysis
   - Compared min value to 25th percentile value and max value to 75th percentile
 - Performed data correlation tests
 - Performed feature engineering
   - Used Nelson’s rule for outlier removal
  - Nelson’s rule: Any data point 3 standard deviations away from the mean are considered outliers
 - Performed data normalisation using MinMaxScaler
 - Performed train:validation: test split in the ratio ~ 70:20:10
### 3. Model Training and Evaluation
 - we should define metrics to measure the performance of our model.
 - Defined the following model evaluation metrics
   - accuracy-score
   - roc_auc_score
   - confusion_matrix
 - Trained a baseline Decision Tree model with default hyper-parameter values and saw that the model overfitted the dataset
 - Performed hyperparameter tuning using a grid search approach, which resulted in a well-generalized model
 - Trained the following models along with hyperparameter tuning:
   - Neural networks
   - AdaBoost
   - Support Vector Machines
   - K Nearest Neighbours
 - Saved the model’s weight using joblib
```python
from joblib import dump
dump(tuned_adaBoost, "aditya_model1_adaboost.joblib")
```
 - we first imported 'dump' method from the joblib package, which helps in saving the model. You then pass the model that you wish to save and the file name by which you want to save as attributes to the dump() function. This saves the model in the working directory. 
 - To load the model, you can simply use the following code : `model = joblib.load('aditya_model1_adaboost.joblib')`
### 4. Introduction to Inference Process
 - Inference, here, refers to getting predictions on unseen data using pre-trained models
 - The inference notebook is relatively cleaner and smaller than the training notebook.
   - The reason behind this is that the training notebook is usually where you do a lot of experimentation and come up with the best model, features and data pre-processing steps. Once that is ready, you replicate that for any new unseen data in the inference notebook.
### 5. Roadmap
 - The following issues were identified in the inference process.
   - Code is not modularised. This means that we will have difficulty maintaining our code base. Unmodularised code is difficult to debug, read, and test.
   - Constant values are not stored in a file. This creates difficulty in configuring the constant values later.
   - Difficult to identify the python libraries that are used because they are not imported in one place.
   - Improper documentation of the code
   - The variable names used are not very meaningful.
### 6. Code Modularization
 - how modularizing our code helps us:
   - Modular code is easier to debug
   - Modular code is easier to read
   - Quality Assurance is easier in modular code
 - **Do not repeat yourself** (DRY) principle helps us organize our code properly and improves readability, making it easy to work with our code.
### 7. Code Documentation
 - Documenting will improve our code’s readability and will enable smoother collaboration with other team members
 - For documenting our code, we used:
   - **Docstrings**: For documenting what a function/class does. 
   - **Inline comments**: For documenting certain parts of code that might be difficult to understand
 - The information that needs to be included in the documentation:
   - What the function is doing?
   - Inputs of the function
   - Output of the function
   - Inline comments to mention key steps
### 8. Code Linting with Pycodestyle
 - our code should follow pep-8 guidelines
 - To run 'pycodestyle', use the following command `pycodestyle –first <filename>.py`
 - ‘pycodestyle’ points out the exact location and type of linting issue that we have in our code
### 9. Testing the code
 - With modularizing, we have ensured that it is easier for us to debug and make changes to our code. With proper documentation and linting, we have made sure that others can read our code
 - We create test cases that the new function has to pass so as to verify that the new function is working appropriately
 - An important thing to note is that we must follow the test_<function/class name>.py naming convention when naming our unit test files
 - Performed unit testing using pytest. An important thing to note is that the command used to run pytest is <pytest -q>. -q suppresses all unnecessary messages
 - thumb rules for creating unit test cases, which are as follows:
  - Test input of the function for the length of the input, data type etc.
  - Test output of the function for the length of the input, data type etc.
  - Test the core logic of the function
### 10. Converting Notebooks to Scripts
 - Advantages of scripting : 
   - **Code versioning**: Code versioning is very difficult in notebooks and for industrial use, we need to version our code.
   - **Difficult to execute**: It is difficult to execute your code from a notebook environment in servers.
 - Convert notebook to script:
   - define the main function as a starting point for the execution of code.
   - adding arg parser for taking inputs from the users whenever necessary. The code snippet for the same is below.
     `parser = argparse.ArgumentParser(description='Running inference pipeline')`
 - Once defined we add the arguments that a user can pass.
   ```python
   parser.add_argument('--model',
                        default='adaboost',
                        help='select algorithm: svm or adaboost')
   ```
 - Now we create a conditional which checks the arguments passed by the users and selects the required model
   ```python
    args = parser.parse_args()
    if(args.model == 'svm'):
        model_name = 'aditya_model2_svm.joblib'
    else:
        model_name = 'aditya_model1_adaboost.joblib'
    ```
 - The final Python script: **main.py**, which determines the start of any code/ task execution
### 11. Handling Exceptions and Logging Error
 - logging in production-level systems helped us track our system, thus helping in identifying points of failure and bugs
# 2. Introduction to MLOps
## 1. MLOps as a Practice
### 1. Module Introduction
 - MLOps is the deployment of an ML model and creating an API endpoint from it.
 - Machine Learning Operations (MLOps) allows organizations to remove many of the obstacles they face in creating production-level ML solutions by providing a technical backbone for managing the ML life cycle
### 2. Session Introduction
 - **State of ML in production**: We will understand what the current state of production is. 
 - **Origins of MLOps**: We will see when and where the term ‘MLOps’ came into existence. We will majorly look into the hidden technical debts in machine 
learning systems.
 - **MLOps vs DevOps**: We will see how MLOps, which has its roots in DevOps, is significantly different from DevOps at the fundamental level.
 - **MLOps best practices**: Once we have defined MLOps as a practice, we will look into the best practices that a company needs to follow to put ML models into production.
### 3. Current State of ML Model in Production
 - There is so much advancement happening in this industry, but many companies are still struggling to get the models into production
 - The longer the deployment of the model takes, the lesser becomes the value of the models. This is because the data, patterns and the industry change so rapidly that the model that you built some months back may not be the best model for the current time.
 - Many companies who have successfully put models into production were not able to maintain them.
 - The major issues with ML model failures are
   1. Model bias 
   2. Actual data being different from the historical data that we have trained our model on
   3. No proper rollbacks
   4. No stringent testing among others
 - proper processes need to be in place before you move your AI model into production.
### 4. Origin of MLOps
 - Google released a prominent paper called Hidden Technical Debt in Machine Learning Systems in NIPS 2015. Google applied the technical debt framework to machine learning systems and showed that they had designed a way to ensure technical debt
 - MLOps has its origins in DevOps, with its primary goal of bridging the gap between development and operations. But when it comes to machine learning, we try to extend these DevOps principles to fit the requirements of machine learning system development
 - Technical debt occurs when you take shortcuts in the design or development process to move fast.
 - In software systems, technical debt can occur in scenarios where you wrote a code and put it into production without documentation or testing it
 - Development team might want to get the best model into production and operations team wants to keep the uptime to maximum
 - Developing and deploying machine learning systems is relatively fast and cheap, but maintaining them is costly
 - additional technical debt in machine learning systems:
   - Machine learning systems have a special capacity to incur technical debt than traditional software because machine learning models are intrinsically very dynamic; hence, you need to keep tracking them before they become stale.
### 5. Machine Learning Software vs Traditional Software
 - MLOps = ModelOps + DataOps + DevOps
 - |DevOps|MLOps|
   |------|-----|
   |![img](https://i.imgur.com/RmKt20x.png)|![img](https://i.imgur.com/iiqHN96.png)|
 - The differences between traditional and machine learning softwares
 - ![img](https://i.imgur.com/KO1R22z.png)
   1. Traditional softwares are deterministic, as logic is provided to them, whereas in machine learning softwares are very probabilistic, as we derive logic as an output.
   2. In traditional software, there are only code-level tests, whereas in machine learning software, we have to test the code for data processing and models as well.
   3. In traditional softwares, monitoring helps track the availability and performance of the compute resources, but in machine learning softwares, we also have to monitor the data patterns and model results. Take the example of Meta labelling images of black men as primates. Although this service was running and labelling these images, the actual model was completely flawed.
### 6. MLOps as a Practice
 - One of the major principles of MLOps is the reduction of complexity and deletion of unused features
 - Every feature or data source that is available need not to be taken into consideration while building the model for inference. There can be cases where a data source fails or provides error in data. This will cause the entire system to go down. Hence, it is suggested to keep the dataset as simple as possible
 - Explicitly deprioritise machine learning gains and aim for a neutral first launch. This first launch or first release might even be the baseline model. A baseline model is key because it is a reference point for further iterations of the product
 - Best practices of MLOps
   1. **Automating as much as possible**: There can be different types of automation, such as automated testing, automated training, automated pipelines, etc.
   2. **Testing**: Testing is necessary for data, models and code used for integrating all the elements.
Adopting monitoring and alerting: Monitoring is very important in the machine learning context because of the silent failures that happened in the case of Twitterbot and Zillow. 
   3. **Explainability over performance**: Being able to explain why you are making a certain prediction is often more valuable to the business than the prediction itself. So, in many contexts, try to stick to explainable modelling approaches. 
   4. **Doing risk assessments**: Before pushing your machine learning models into production, make sure that you spend some time doing risk assessments so that your model is robust and does not fail in production.  Ensure you have a plan of action because you might end up in a scenario that will deeply hurt your brand or even cause the failure of your startup. 
   5. **Automated rollbacks**: Automated rollbacks are necessary in case of any disaster.
### 7. Session Summary
   1. **State of Machine Learning in Production**: According to different business reports we looked at, you understood that the state of machine learning in production is not very promising today. MLOps as a practice is an evolving field that is trying to tackle the issues faced when putting a model into production.
   2. **Origins of MLOps**: ‘MLOps’ as a term came into existence in the year 2015 when the paper Hidden Technical Debt in Machine Learning Systems was published by Google.
   3. **MLOps vs DevOps**: MLOps has its roots in DevOps and is deeply inspired by it, but it is a little different from DevOps, as it is probabilistic in nature. It also has complexities of the model and the data phases in addition to all the complexities of traditional software.
   4. **MLOps as a practice**: You have learnt about MLOps as a practice rather than a set of tools. There are various practices of MLOps that are adopted by the industry. We have seen a few of the prominent practices of MLOps from the research paper.
## 2. ML System Design Process
### 1. Session Introduction
 - After deploying an ML model, you must begin a continuous process of scoring it, monitoring it and performing other maintenance tasks related to it.
 - The major reason for origination of MLOps as a practice was that ML systems incurred significantly high technical debts.
 - One of the major changes businesses saw was the change in customer behaviour during the COVID-19 pandemic
 - ![img](https://i.imgur.com/OqLMgsE.png)
 - **ML model vs ML system**: Until now, you have developed your code in a Jupyter Notebook and have also tried to save the model parameters in joblib files. ML systems have many components other than ML model.
  - **Design-thinking process**: You will learn about design-thinking process for a product life cycle. 
  - **ML systems design process**: You will understand how to inculcate the product life cycle in the ML system process and get to know how different stakeholders get involved at different stages.
### 2. ML Model vs ML System
 - A system is a whole unit that consists of parts, each of which can affect its behaviour or its properties
 - ![Components of ML System](https://i.imgur.com/iO2jGCT.png)
### 3. Design-Thinking Process
 - Design thinking is a process that involves solving problems creatively. A design mindset can be applied to any life situation, and it aids in making decisions by helping one consider the bigger picture
 ![img](https://i.imgur.com/vkkLojY.png)
 - The five steps in the process of design thinking are as follows:
   1. **Empathise** :
      - Who are the users ?
      - Put the user at the centre and understand all the problems that they face
      - The end users of the application may not be the users of your product
      - This stage is all about asking the right questions and gaining the relevant insights to formulate the core objective.
   2. **Define** :
      - At this stage, all the problems are navigated for the user, and the problem that will generate the maximum return on investment is chosen. We establish criteria for ranking and evaluating solutions/designs on the basis of feasibility.
      - for ex: Telecom churn case the problems that sales and marketing team needs help answering are: 
         - Can you tell us which customers are likely to leave us within the next X months? 
         - Can you provide any insights into why they are not continuing their subscription?
         - Can you create an automated mailing systems to the customers who are churning?
      - After careful consideration of feasibility, your team has decided that you will create an ML model for customers who will churn in the next 1 month and create an explainable model which will give insights into why customers are churning
      - decision was taken by taking into account the feasibility of each solution and the resources available to us.
   3. **Ideate** : 
      - Ideation is about navigating the potential solution space for these problem statements. This is the brainstorming phase, where the team members who are involved in developing the product come together to ideate possible solutions.
   4. **Prototype** : 
      - At this stage, we build a set of potential solutions that we aim to test in the ‘real’ world. An ideal experiment or prototype will help you assess viability, usability, feasibility and value with the least amount of labour.
      - Your prototype does not have to be the best product at one go. Rather, it should have the potential to measure the metrics. It should have the ability to adapt to changes. 
   5. **Test** : 
      - The final stage is all about exposing your prototype to the environment it is intended to operate within. 
      - Based on the results of these tests, we measure and estimate the viability, usability, feasibility and value of the potential solutions/designs
 - the end user is also a part of the design thinking process
 - The design-thinking process has the following characteristics: 
   - **User-centric approach** : The user is kept at the centre of the product design process.
   - **Non-linear process** : In some cases, you might have to go back and change your prototype or change the idea in ideation stage or you can entirely start making the product from scratch and start from empathise stage. In this changing world, customers’ needs change so fast that it is always a non-linear process.
   - **Rapid prototyping and testing** :  customer needs change fast. Hence, you must have a process whereby you can create rapid prototypes and test them efficiently to get user feedback
   - **Baseline approach**: A baseline is the simplest solution that you want to put in production. But this does not mean that you can create any random model. Certain criteria must be adhered to. The performance of the baseline model should be better than the approach that is being followed in the present stage.
   - **Solving the right problem** : Often, businesses end up solving the wrong problems, and doing this does not yield any results. You must be careful if you are solving the root cause of the problem or the surface-level problem.
 - Many templates are available for the product design framework, but the main principles remain the same. While this template will initially be completed in sequential order, it will naturally involve non-linear engagement based on iterative feedback.
 - We should follow this template for every major release of our products so the decision-making is transparent and documented.
 ![ML Canvas](https://i.imgur.com/LKjgiaN.png)
### 4. ML Development and Operation Process
 - **ML Development Process**
 ![ML Development Process](https://i.imgur.com/OXAzTtW.png)
   - **Data acquisition**: “Garbage in, garbage out”
     - In this phase, you collect data sets from different sources. It is one of the most important steps, as the data that you collect will determine how well your model works
   - **Exploratory Data Analysis (EDA)** : 
     - At this stage, you understand the different variables in your data, their distributions and interactions. This helps you in data cleaning as well as in feature engineering. 
   - **Feature and model development** : 
     - At this stage, you develop features from the raw data using proper pre-processing. After you have developed your features, you try out different models that are relevant to your use case.
   - **Model training** :
     - At this stage, you train your model by changing hyper parameters or the configurations.
   - **Model validation** : 
     - You test your final model on the data that you have kept aside for testing and validation and decide if the model that you have trained is good enough to be moved to production. 
     - During this stage, data scientists are the ones working on the project.
 - **ML Ops Stages** 
 ![ML Ops Stages](https://i.imgur.com/3gQSVCm.png)
    - **Build**: At this stage, you convert a Jupyter notebook into Python scripts. We also have to serialise the model. Serialising the model means saving the parameters of the final model as a pkl or joblib file. We did something similar on heart disease classification in the previous module.
    - **Test**: At this stage, we perform different types of testing. Unit testing is applied to functions in the Python script. We also have to check data and model tests. We test if the data that we are receiving in the production environment has the same data type and schema as that of the training data. In model tests, we check if the metrics we are achieving are the same as before.
    - **Release**: At this stage, we version the code, model and data. We create different versions for different users. We also perform beta testing at this stage to decide which version works better for which users. For example, whenever facebook launches a new feature, it is not released to every user but to a selected few users at the beginning. After careful evaluation of the feature, it is launched for all the users.
    - **Deploy**: At this stage, you deploy the model into a central server where all the users of that particular version can use it. This is similar to publishing a website. Initially, you work on your local system to make changes to the website to make it functional so users can use it. But then after you publish it by hosting it on a server, the website becomes available for everyone to access.
    - **Monitor**: After you have deployed a model, you must monitor it for different issues such as data drift and model drift. At this stage, the ML operations team and ML engineers are involved.
### 5. ML System Design Process
 - ![ML System Design Process](https://i.imgur.com/CQfy7i7.png)
 - ![Proper ML System ](https://i.imgur.com/zreoKYK.png)
 - the MLOps life cycle has the following features:
    - Iterative process of improvement
    - User-centric approach
    - Robust and reproducible models/results
    - Scalable and sustainable process
### 6. Session Summary
 - You learnt the following in this session:
   - **ML model vs ML system**: You learnt about the differences between an ML model and an ML system. ML model is a small part of an ML system. ML systems consist of multiple parts such as infrastructure, monitoring, testing, process management tools and data sources.  If you concentrate on only the ML model and not the system as a whole, the system fails. This is because a system works only if all the parts work together in proper synchronisation.
   - **Design thinking process**: You learnt how to apply design-thinking processes to any product. We learnt the design thinking process of a product and included it in our ML system design process.
   - **ML systems design process**: You learnt how to apply the product design process to the development process and operations cycle. This is important as you must know what each team is working on and where collaboration is required.
 
## 3. Building Blocks of MLOps Stack
### 1. Session Introduction
 - Without MLOps practices, taking any ML model from ideation to the deployment phase is extremely time-consuming. But with MLOps practices, this time can be reduced.
 - To build a scalable, robust and reproducible ML system, it is essential to follow MLOps principles
### 2. ML Development
 - ![Data and Model Management](https://i.imgur.com/X7ZwWQO.png)
 - For industrial ML solutions, we have to do model development in a rapid manner. We have many steps to do exploratory data analysis, which can be done by one line of code by using [Pandas Profiling](https://pandas-profiling.ydata.ai/docs/master/index.html)
 - Similarly, model development and hyperparameter tuning can be automated using tools like [PyCaret ](https://pycaret.org/)and [Optuna](https://optuna.org/) that facilitate rapid experimentation
 - A few tools for performing rapid experimentation are shown in the image given below.
 - |Experimentation tools|
   |---------------------|
   |![Tools](https://i.imgur.com/Bi3wVec.png)|
 - To aid the experiment tracking process, there are tools that help in tracking different experiments that you perform in your project.
 - You can log the metrics and compare and choose the best model for deployment. Tools used in experiment tracking are shown in the image provided below.
 - |Experiment Tracking tools|
   |-------------------------|
   |![Experiment Tracking tools](https://i.imgur.com/YBsJUt4.png)|
   - [neptune.ai](https://neptune.ai/home?utm_source=googleads&utm_medium=googleads&utm_campaign=brand_ads&gclid=CjwKCAjwlqOXBhBqEiwA-hhitCaa_fH8CEaggj9zzVrdTAAmVo0gSTxPowesY_zba2POiRUT0YUiFxoC62MQAvD_BwE): Neptune helps you automate and standardize things when your team grows or modelling gets to scale. It lets you log, organize, visualize, register, and share all your models and experiments in a single place.
   - [MLflow](https://mlflow.org/): It is an open-source platform to manage the ML lifecycle, including experimentation, reproducibility, deployment, and a central model registry
   - [Valohai](https://valohai.com/): Valohai is an MLOps platform that automates everything from data extraction to model deployment.
   - [Weights & Biases](https://wandb.ai/site): It is an MLOps platform to build better models faster with experiment tracking, dataset versioning, and model management
   - [ClearML](https://clear.ml/): ​​Easily Develop, Orchestrate, and Automate ML Workflows at Scale
### 3. Training Operationalization & Continuous Training
 - **Training operationalization** focuses on automating training by converting Notebooks to scripts, following the best practices around modular coding and testing, among others
   - The inference process - Not everything written in the training notebook was used in building the solution
   - Figuring out the code and then converting Jupyter Notebooks to modularised Python scripts using recommended software engineering practices, such as code modularisation, code optimisation, exceptional handling and code documentation, helps in the easy deployment of scripts in production systems.
 - **Continuous training** : The continuous training pipeline helps in retraining the model as and when required. Continuous training pipeline consists of other pipelines, such as the continuous integration and continuous testing pipelines
   - The continuous integration pipeline helps integrate the code changes made to the data or the model pipelines due to issues detected at any other stage in the MLOps life cycle
   - The continuous testing pipeline ensures that the data and model pipelines, after integration, pass the required tests.
 - Some tools that help create these continuous training pipelines are shown in the image given below
 - |Continuous Training tools|
   |-------------------------|
   | ![Continuous Training tools](https://i.imgur.com/iEEverv.png)|
### 4. Model Deployment
 - model deployment is nothing but the creation of an inference pipeline and then the continuous integration and deployment (CI/CD) of the same
 - There are specific CI/CD tools for this task, which are shown in the image given below
 - |CI/CD tools|
   |-----------|
   |![CI/CD tools](https://i.imgur.com/xIeplWo.png)|
 - |Deployment tools|
   |----------------|
   |![Deployment tools](https://i.imgur.com/hVuuuCG.png)|
### 5. Prediction Serving
 - Prediction serving is the process of providing model predictions to end users. This may vary depending upon who your end user is.
 - One of the most common methods for prediction serving is the creation of  [APIs](https://aws.amazon.com/what-is/api/#:~:text=API%20stands%20for%20Application%20Programming,other%20using%20requests%20and%20responses.). API helps in the creation of an endpoint through which you connect the model to the application. The results that the model generates can be relayed through the API to the application.
 - |API Tools|
   |---------|
   |![API Tools](https://i.imgur.com/ZWMJzeY.png)|
 - There are multiple ways to serve model results in an MLOps system, depending on the end user. 
   - Real time prediction : In the case of song recommendation systems, the recommendations have to be generated in near real-time, and hence, prediction serving is done in real-time
   - Batch process : In the customer churn example, the end users are internal teams who plan to target churn predicted customers with some offers. Thus, prediction serving here is a batch process and can be done through an API, a JSON file or a CSV file, depending on what works best for the end user.
### 6. Continuous Monitoring
 - After successful delivery, the model needs to be monitored to detect anomalies, if any, and keep a check on the model's performance
 - In the continuous monitoring phase, we monitor the system's performance, the model's performance and certain elements specific to the ML solutions, like [data drift, concept drift](https://towardsdatascience.com/the-what-why-and-how-of-model-drift-38c2af0e97ee) and model bias
 - In a software system, we monitor the complete system to check for delays in responses, errors and exceptions. But in ML solutions, the focus is more on the data and the performance of the model.
 - Given below are some tools used in the industry for continuous monitoring.
 - |Continuous Monitoring tools|
   |---------------------------|
   |![Continuous monitoring tools](https://i.imgur.com/9z7eQSI.png)|
### 7. Data and Model Management
 - Data and model management is essential for regulating ML artefacts and ensuring their integrity, traceability and compliance. 
 - Data and modelling management can help make ML assets more shareable, reusable and discoverable. 
 - Data and model management employs security management of different versions of data and models. 
 - infrastructure of the ML system can be analysed using : 
   - **Compute**: This indicates the computational power of an ML model. Some models, like deep learning models, require higher computational power to generate predictions, whereas some simple models require low compute power. So, the compute power is decided on the basis of the algorithm used in the MLOps system.
    - **Storage**: To store different versions of the data and the model, the storage part of the infrastructure should be large. It should also ensure the security of the versions that are getting stored.
    - **Cloud, On-Prem or Edge**: There are different ways to deploy an ML model. Most ML models are deployed on cloud systems, as the cloud can be accessed from anywhere. Some ML models are deployed on on-prem systems that are located in specific premises. Unlike cloud deployment, these can be accessed only within the premises of the system and not remotely. Other than these, ML models can run on edge devices, such as cell phones, smart watches, Raspberry Pi and Arduino, which are portable and lightweight but with restricted storage and compute power
 - Some of the services shown below provide infrastructure for building an MLOps system.
 - |Infra Services tools|
   |--------------------|
   |![Infra tools](https://i.imgur.com/FfLvQm4.png)|
 - Kubeflow, which can be used in all the phases of the life cycle
 - It is important to understand software engineering to make a career in ML engineering to be able to integrate ML solutions with existing software systems. 
 - While writing code, it is important to document, review and refactor the code
 - You should always ensure that you write clean code for others to understand the logic and the thought process behind writing the code.  -  
 - This also helps in the collaboration of large codebases. 
 - Try thinking holistically to come up with best solutions that help end users meet their goals. 
 - Finally, try keeping the solution simple, as complex solutions can confuse business stakeholders.
### 8. Session Summary
 - The different phases of the life cycle are as follows:
   - **ML development**: This phase involves rapid experimentation to select a suitable model with the end goal of creating a baseline model.
   - **Training operationalisation**: This involves converting useful code from a Jupyter Notebook to Python scripts for optimisation.
   - **Continuous training**: This involves automating the training process so that it can be trained automatically whenever live data comes in.
   - **Model deployment**: This phase involves the actual deployment of the model by creating an inference pipeline and through continuous integration and deployment of the same pipeline.
   - **Prediction serving**: This phase usually involves creating APIs to deliver the model predictions to the end user.
   - **Continuous monitoring**: In this phase, we constantly monitor the model’s performance to continuously integrate and deploy any changes required due to model/concept drift.
   - **Data and model management**: This part talks about choosing the correct infrastructure to ensure the security of data and models.
# 3. Designing Machine Learning Systems
## 1. Identifying Business Context
### 1. Course Overview
- The ML system depends upon the the use case you are working with and thus varies along the business needs and infrastructure.
 - Upon understanding the business objectives and requirements, you will translate them into a set of objectives that’ll act as a guide for model development and operationalisation
 - The primary learning objectives are: 
   - Identifying the business context
   - Experimenting with data and models using MLflow
   - Automating and orchestrating pipelines with Airflow
   - Building continually learning infrastructure
   - Creating a monitoring pipeline for model observability
 - there are four core parts in this course:
   - **Designing Machine Learning Systems**: Here, you will learn the context settings for business. To do that, you will learn about the Product Requirements Document (PRD) and then create the system design, which will give you a solution that meets all the requirements. You will also do conventional ML work such as data analysis, feature engineering and modelling. To bring automation to the traditional model-building approach, you will use tools such as PyCaret, pandas profiling and MLflow. You will also analyse and compare all the models created during experimentation on MLflow that will help you in selecting the model that best serves the requirements of  evaluation metrics and model stability.
   - **Automating and Orchestrating Pipelines with Airflow**: Here, you will learn Airflow and convert the raw code and functions into directed acyclic graphs (DAGs) that can be executed automatically based on a schedule or an event.
   - **Building Continually Learning Infrastructure**: Here, you will learn to build training pipelines and testing scenarios for functions and Airflow graphs. You will also build a dashboard to visualise everything.
   - **Data and Model Monitoring**: The main task here is to monitor the model's performance on the live/production data. For this, you will build Airflow graphs that automatically check for deviations in data to help you measure and estimate how the model performs in a live environment. Significant deviations would trigger the data and model training pipeline you built earlier, thus closing the MLOps loop
### 2. Module and Session Introduction
 - Background of the problem statement and its business context
 - Creating the product requirements document (PRD) covering the following:
   - Objectives
   - Stakeholder requirements
   - Scoping and feasibility study
 - Creating a system design
   - Problem statement
   - System architecture for the project
### 3. Understanding Business Objectives
 - the formula for calculating churn
 $$Monthly Churn Rate = \frac{Total Churned Users At The End Of The Month}{Total Number Of Users Active In That Month}$$
 - Tackling churn problem
   - **Acquiring new customers**: The company would need to spend a lot of money to acquire new customers. This process takes around 10-15 months to recover the amount spent to acquire the customers, yet there is no guarantee that the new customers will remain in the system for the whole duration. Hence, this is a costly and risky solution.
   - **Upselling existing customers**: The company could try to increase revenue by making the most of the time for which a customer is on the platform by selling value-added features or new types of packages to them. This is not a very effective way of increasing revenue as there are usually very few customers whom you can upsell, and you are doing nothing to retain the existing customers.
   - **Analysing customer churn and making predictions**: The company could focus on retaining existing customers and taking preventive steps before these customers leave the system. Building an MLOps pipeline to predict whether a customer will churn or not and taking corrective action for the customers who are likely to churn will ensure recurring revenue in the long run.
 - MLOps pipeline required because user behaviour is pretty dynamic, and thus, the patterns that will be generated will be dynamic. This is why you need to build an MLOps pipeline that will automate the processes of building models based on changes detected in users' behaviour and reduce the deployment lag.
### 4. Mapping Stakeholders Requirements
 - The various requirements collected from the business and marketing team are summarised in the following table
   |Business Team    |Marketing Team      |
   |-----------------|--------------------|
   |The output is an ML model that can predict customer churn. Also, the results of the model should be interpretable and provide insight about the reasons for exit. |A weekly report should be sent via email containing all the details of the users who are about to churn.|
   |The model should reduce churn by 7% and adapt to users' new dynamic behaviour.|The prediction report should be sent one month before the actual churn, so that corrective action can be taken in time.|
   |The entire system needs to be completely automated, and the overall time frame is 6 months to execute.|The model should also help in selecting the optimum discounts that can be given to the users who are about to churn.|
 - Requirements Categorization
   - **Must have**: These are crucial to deliver.
   - **Good to have**: These are not essential, but the product will have better features if they are delivered.
   - **Out of scope**: These are things that are not possible. These features are not feasible and can be picked only when the ‘must have’ features have been delivered.
 - |Must Have |Good to have | Out of scope |
   |----------|-------------|--------------|
   |The output is a machine learning model that can predict customer churn. | The model results should be interpretable for analysing the reasons for customers' exit.|The model should be capable of reducing churn by 7%. |
   |The model should be capable of reducing the churn by 2-3%. |A weekly report should be sent via email containing the details of users who are about to churn. | An entirely automated (no manual intervention) system should be developed in 6 months.|
   |The model should be able to adapt to the new dynamic behaviour of the user. |  | The model should also help select the optimum discounts that can be sent to a user who is about to churn.|
   |The prediction report should be sent one month prior to the actual churn to enable corrective action to be taken. |  |  |
 - Divide the customers into categories
   - Calculate the probability of a user getting churned in the next 30 days using an ML model.
   - All the probable churned users should be assigned an action category (bucket) A, B or C based on their probability.
     - 'A' is the bucket with a very high probability of churning and 'C' has the lowest probability of churning.
     - The marketing team can then use this bucket to assign the discount to the respective customer.
       - A (users who will churn anyway): To retain them, the company might need to call them and understand their pain points and try to address them.
       - B (users who are on the fence): To retain them, the company can provide discounts on their subscriptions.
       - C (users who will be retained anyway): The company does not need to focus much on them as they will not churn. However, the marketing team can send personalized emails to show them appreciation. 
  ![User's propensity to churn](https://i.imgur.com/hx2R4RJ.png)
 - **Checklist **: [comprehensive machine learning checklist](https://microsoft.github.io/code-with-engineering-playbook/machine-learning/ml-feasibility-study/) while performing the feasibility study
   - Understanding the policies around sharing and sourcing data: They would need to check that it is technically feasible to access the data and that the team has all the required access from stakeholders. 
   - Checking if, historically, labels are present in data: If not, then the building of that mapping should be adjusted in the timeline. 
   - Getting a data quality evaluation from the data stakeholders: The team needs to be aware of the correctness of the data since everything will be built around those inputs. 
   - Evaluating thoroughly that the problem being solved is an ML problem and can be solved by building a model.
### 5. PRD Summary
 - the entire process of creating the PRD:
   - Identified the problem that the company is facing and how it is affecting their business and growth.
   - Proposed multiple solutions to the problem and concluded that building an ML model will help predict whether a customer will churn or not. You also looked at the steps required to retain customers.
   - Gathered requirements from different stakeholders, checked the feasibility of these requirements and defined the scope of the project.
   - Defined the success metrics for the project.
### 6. Understanding and Evaluating Data
 - The first task is to access and evaluate the data. The data comes from several sources and contains information about each user's subscription and streaming activities.
 - Create the final data, by merging the data sources using the primary key. The resulting data will be stored in a feature repository containing all the necessary user behavior features for model training.
 - The features created/engineered from the data are the ‘fuel’ for a model. While creating an ML system, it is essential to have a feature store/repository that can act as an interface between the models and the data. 
 - The feature store is a central repository where you can either create or update groups of features developed from multiple data sources. Using the feature store, you can quickly train models or just retrieve the features whenever the model needs to make predictions.
 - A feature store helps you in
   - Providing consistent features for model training and prediction: the features, once saved in the feature store, can be used in model prediction/inference. This helps in avoiding the repetition of the same steps while performing model prediction. 
   - Sharing and Reusing of features across teams: Feature store enables re-use and discoverability on ML use cases across organizations. Data scientists can save/register the final features in the feature store, which can be easily accessed by different teams for any other purpose.
   - Isolation between data and model: ML workflow consists of complicated systems and components. Feature stores act as a bridge between different ML pipeline and data engineering pipeline and thus yields efficiency and avoid any complexities.
### 7. Development and Production Environment
 - The ML system is designed considering all the components, tools, methods and procedures to help deliver the overall requirements drafted earlier in the PRD
 - The system architecture is divided into two environments:
   - **Development environment**: This environment is structured to help you understand which model will perform the best for the given problem statement and data. This is an environment where you can perform rapid experimentation around data and models. 
   - **Production environment**: This environment is where you operationalise the best model identified from the development environment/stage.
 - **Development Environment**:  model development in the development environment is an interactive process and broadly consists of the following steps
  ![Development flow](https://i.imgur.com/2xD9zuW.png)
   - **Exploratory data analysis**: In this step, you will understand the patterns and infer insights from the given data using data visualisations. Some of the tools used in this stage will be Pandas Profiling, matplotlib, Seaborn etc. 
   - **Data preparation**: Once you have understood the data and its distribution, you can move to the other operations to perform cleaning, pre-processing and feature engineering on the given data. This step is crucial for performing experimentation using the features extracted from the data. 
   - **Model training and tuning**: You can start building the model using the features extracted from the previous step. As you learned in the previous module, **rapid experimentation** is essential to selecting the baseline model in this stage. Here, you can experiment with multiple models/algorithms; however, it is essential to strategise which models you want to select. For your use case, you will majorly work with classical ML models owing to their simplicity and explainability.  
     - PyCaret helps with code automation and lets you build different modelling experiments quickly without worrying about building code. 
     - MLflow will help you track every experiment and log parameters, models, artifacts, metadata, accuracy numbers, timestamps, execution time, etc.
   - **Model validation**: In this step, based on the performance of all the candidates (models used for experimentation), you will select the best one that meets the evaluation criteria (recall or lower false Negatives). If it doesn’t meet the standards, you must go back and experiment until you reach acceptable numbers. 
   - **Model serving**: Once you have finalised the best-performing model, you can directly serve the model as an API for end users/stakeholders to consume. 

 - **Production Environment**: ML system's success criterion is an average reduction of 3-4%, it is essential that it keeps accurately predicting on the live data for a prolonged duration, let’s say for three months.
   - As soon as new data comes in, you should retrain your old model (linear regression) and update its parameters by training it on the most recent data so as to capture the evolving and emerging patterns. This is a characteristic of the continuous learning/training that you’ll build as part of your ML system.
   - The continuous training pipeline can re-train your model whenever there is a change in the live data. Therefore, this helps create a robust system that can account for dynamic user behaviours.
   - a development environment by itself isn't enough to create an ML system. You need to move away from your conventional ML workflow and bring in the production environment, which can help manage the dynamic patterns of live data. 
   - The concept of the pipeline is introduced to split up your machine learning workflows into independent, reusable, modular parts that can then be integrated together to serve any task like feature creation, model training, prediction serving, etc.
   - An ML pipeline is made up of multiple components which need to be reusable, composable, and potentially shareable across the entire ML pipeline
   - different components of the production environment
  ![Workflow of production stage environment](https://i.imgur.com/nWYXJHg.png)
     - **Data and training pipeline**: This component focuses on automating model training by converting the code developed in notebooks to Python scripts. With automation coupled with using a feature store, the data and training pipelines can run whenever there is any change in the live data. This helps in the continuous delivery of existing deployed models after it is re-trained on the newly transformed data stored in the feature store. The tool used for automation in this stage is Airflow.
  ![Data and Training pipeline](https://i.imgur.com/5FWXWpT.png)
     - **Testing**: In this step, you will test the different methods used in data preparation, feature extraction and model validation to effectively track whether all the components are working in the desired manner.  The tests applied here are unit tests, integration tests, and user acceptance testing (UAT). If the model passes all these tests, it can be moved to production, that is, it can be used for making inferences/predictions. Therefore, testing helps in the continuous integration of models trained on new data. 
  ![Workflow for the testing component](https://i.imgur.com/lR8eLr1.png)
     - **Inference**: In this stage, once the model/code passes all the tests, you will go ahead and deploy the model for serving predictions. The tool used in this stage is Streamlit, with  MLflow Serving for quickly deploying the models.
  ![Inference](https://i.imgur.com/5PH5CNi.png)
     - **Data and model monitoring**: Keeping a continuous check on the deployed model is essential for tracking the model performance and ensuring that the model doesn't go stale. It signals what action needs to be performed based on any changes in the live data. The ‘trigger’ connected to this component decides what action to take: model experimentation or model retraining. The tool used in this stage for monitoring any data drifts is called Evidently.
  ![Data and Model Monitoring](https://i.imgur.com/zajGsLX.png)
### 8. Automated Data and Training Pipelines
 - A DAG or a Direct Acyclic Graph in Airflow describes a sequence of execution steps or tasks in the complex non-recurring computation. It is acyclic because the graph or the sequence of steps cannot form a loop. Simply put, they cannot be cyclic.
 - Every component you see in the workflow for our use case, the data pipeline, the training pipeline or the inference pipeline, are in themselves smaller DAGs.
 - Building Automated Data and Training Pipelines
   - You will primarily build Airflow DAGs (directed acyclic graphs), which are acyclic graphs for executing tasks. 
   - All you have to do at this stage is to convert your raw code for data preparation, feature engineering, model training and validation from your notebooks into Python functions. These can then be converted into Airflow DAGs, such that they can be executed automatically based on some time or action triggers. 
   - Note: At this stage, you will not be automating the EDA part because of two  main reasons:
     - EDA requires manual intervention to understand and interpret the results.
     - EDA is not required in the data pipeline because you perform the data preparation steps in the same way as you did in the development phase/environment. Hence, you do not need EDA to figure out the data transformations and preparation as you already have them from the development environment. 
   - In the production environment, you will constantly keep track of your model in the model training pipeline using MLflow as you would have done in the development environment.
   - In the training pipeline, you won’t perform the rapid experimentation again as you did in the development environment. As Lavi mentioned, you simply use the best model that you identified earlier in the development stage. You load this model with all its parameters and hyperparameters. Now, there are two ways of training this loaded model in the model pipeline whenever new data comes in: 
     - You can fit the model on the new data by keeping the hyperparameters as they are, that is, retrain the model without changing the hyperparameters.
     - You can both fit and tune the hyperparameters on the new data, that is, retrain the model by exploring the hyperparameter space.
   - Whatever method you use to retrain the model on new data, all the experiments get logged on the MLflow server as the training pipeline is connected to the MLfLow tracking server that keeps logs of every model that runs in the training pipeline.
   - Therefore, this part is also called  ‘continuous training’, as the same model is continuously trained with the new data. 
 - Using the MLflow registry, which is the model-management feature of MLflow, you can manage different versions of your model and push them into various stages as and when needed.
 - There are three stages in the model registry: 'None', 'Staging', and 'Production
 -  Labelling the different versions of a model as ‘None’, ‘Staging’, or ‘Production’ helps you decide which model or version of a model should be put into production, that is, for making inferences in the inference pipeline.
   - once the final model is received from the model training pipeline, the model and its details are logged in the model registry. This model can then be tested on the validation data, completely unseen by the model. It can then go through unit and integration tests using Pytest. 
   - Once all the tests are successfully validated (indicating the successful integration of data and training pipeline), the model will be pushed to 'staging', where it will be used to predict churn on real-world data. Here, you perform the UAT (user acceptance testing), that is, you provide the model with sample data that mimics live data. Once the model results on this data are as expected and satisfactory, you can finally push the model artifact to ‘Production’. This means that the model can be used for making predictions/ inferences in the inference pipeline.
 - In the Inference stage, you expose the final model from the production stage as an API using a simple FastAPI interface with MLFlow Serve
 - A typical continuous monitoring process consists of the following steps: 
   - In the inference stage, a sample of the request-response (user-model) interaction during prediction serving is captured as serving logs 
   - A comparison is made between the original data/ feature schema or distribution and the generated schema or distribution from the serving logs.
   - If there is any deviation between the two schemas/ distribution, an alert is raised to the respective stakeholders to detect data drift.
 - The next action can be taken based on the deviation detected. This is configured in the component called ‘trigger’. 
   - 1-2% deviation: No action is needed as the deviation is not significant.
   - 5-8% deviation: The data and model training pipelines are triggered for retraining the model with the new data.
   - 10% + deviation: This can occur when the user behaviour changes drastically. In such scenarios, you must go back to the development environment to perform data and model experimentation.
### 9. Data and Concept Drifts
 - No model can live forever. Over time, it will lose its predictive power. Very rarely, a deployed model can serve continuously without any degradation in its performance. It has to be replaced with a new model trained on new data. 
 ![Model Graph basis the retraining time](https://i.imgur.com/oIMHrcr.png)
 - Data drift is a type of drift that occurs when the properties of the independent variable(s) change(s) through time. Because of this, the previously trained model is no longer relevant on the new data and hence, will perform poorly.
 - Concept drift occurs when the relationship between the input and target variables changes over time. 
 - ![Examples of concept Drift](https://i.imgur.com/pQQU927.png)
### 10. System Design Summary
 - Create a development environment for performing rapid data and model experimentation. This will help you in identifying which model performs the best for the given data.
 - Once you have finalised the model, you need to automate the entire process by converting the codes in the notebook to a production-level script. The entire automation process can be done by building DAGs through Airflow.
 - To bring in the characteristics of ‘Continuous Integration & Deployment (CI/CD)', you need to add different protocols for testing the different components of data and training pipelines and it working as a whole. 
 - Finally, you need to build a  continuous monitoring system for active health checks and tracking any model staleness.
## 2. Experimenting with Data and models using MLflow-I
### 1. Session Introduction
 - **beatit.ai** is one of the music streaming startup in South Asia. They offer their services to millions of people, supported by advertising and paid subscriptions. It uses free or discounted trials to entice a customer who arrives on their platform. However, with the arrival of some new competitors and other macroeconomic factors, the company’s churn rate is rising high. 
 - The task at hand is to predict the propensity of customer churn for the company. In the project, we would like to build a model which can predict in advance the customers who are at risk of not renewing the beatit.ai music streaming service after their membership expiration date, based on available data around the user's past activity and interaction logs with the service.
   - 1_Data_preparation.ipynb: In this notebook, you will perform some basic preprocessing for creating a baseline model.
   - 2_ModelBaseline.ipynb: In this notebook, you will be scoping the possibility of creating a baseline model with the available features.
   - 3_Feature_engineering.ipynb: In this notebook, you will explore and add more features to improve model performance.
   - 4_Model_after_feature_engg.ipynb: Once you add more features, you will again perform model building to improve the metrics of the model. Additionally, you will also perform hyperparameter tuning.
### 2. Understanding the Directory Structure
 ![Directory Structure](https://i.imgur.com/S29w8Ma.png)
 - **data**: This folder can be subdivided into four sub-folders.
   - interim: This folder will be used to store the intermediate data on which you will apply the transformations. However, this data will not be the final data.
   - processed: This folder will be used to store the processed form of the intermediate data. The data present here will be the final data that will be used for modelling.
   - profile_report: This folder will store the profile reports generated by pandas profiling in HTML format.
   - raw: This folder contains the raw data coming from different sources or, in simple words, raw .csv files.
 - **database**: This folder will be used to store files related to the databases.  
 - **notebooks**: This folder contains the notebooks that will be used for EDA, feature engineering and finding the best model. Simply, you can think of it as a pre-production space where you will do all sorts of experiments and exploration.
 - **scripts**: In this folder, you will keep supporting scripts, functions, classes etc., which will be used in the data science and machine learning processes. For example, recall that the 'scripts' folders contain the utils.py file. All the functions that you are going to use in your notebooks are written in this file. 
 - before loading the datasets, a series of steps were performed. 
   - First, the path was set to the source folder using the command %cd home.
   - Then, the !pwd command was executed to confirm that you were in the source folder. In the above case, the source folder is /home. 
   - Then you defined this source folder as the root folder. 
   - Finally, you defined the paths to other folders with respect to this root folder.
 - some excepional cases while reading files
  - An empty list is passed as an argument.
  - The file does not exist at the given path.
  - Currently, the function only reads .csv files. What if it is required to read data from a .json file or .txt file? 
### 3. Exploring Datasets
 - Identify the relationship between data like one-to-one OR many-to-one or one-to-many or many-to-many etc
 - Identify incorrect data. Example, some data cannot be zero, some data can not be NaN, some data can not be greater than other columns.
### 4. Compressing Data and Performing EDA
 - **compress_dataframes function** - This function basically takes the list of dataframes as an argument and compresses them so that they take up less space in memory
   - By default, pandas stores all numeric values in the int64 data type, which represents an 8-byte integer. But there are often scenarios where we do not require our data to take up such a huge chunk of memory. For example, the maximum integer value that an int64 data type can store is 2^64, i.e., 9,223,372,036,854,775,807, which is a massive number. These values can also be stored in the int8, int16 or int32 data types depending on the maximum value they need to store
 - Use seaborn count_plot function and observe the data distribution
### 5. EDA Using Pandas Profiling
 - Pandas profiling is an open-source library in Python that is used for generating profile reports for univariate and multivariate analysis for a given dataframe. 
 - pandas profiling helped us understand our data in a much sorted and descriptive manner and enabled us to decide our next steps.
 - the profile report should be saved at some path rather than being embedded in a cell.
 - Using pandas profiling, EDA can be done only with a few lines of code.
 - The ProfileReport function takes the data frame as an input and generates the profile report for the same.
 - Pandas profiling helps you visualise the relationship between two columns with the help of scatter plots.

### 6. Feature Engineering
 - inner join can be used to merge the different datasets with each other.
 - We have used log transformation to handle the skewness in the data.
## 3. Experimenting with Data and models using MLflow-II
### 1. Session Overview
 - [MLflow](https://mlflow.org/) is an open-source platform to manage the ML lifecycle, including experimentation, reproducibility, deployment, and a central model registry.  Therefore it is an excellent solution for tracking all your model development experiments.
 - **Advantages**
   - Tracking all your experiments: MLflow can track all the details of runs and experiments while working with your notebooks/scripts. You don’t have to keep a manual log of all the metrics, hyperparameters, models, etc. 
   - Managing all models in a Centralized Repository: A data science team creates multiple models every day and without a central repository it is difficult to manage models stages: from development to staging, and finally, to archiving or production. MLflow helps in storing all the runs that you do in a centralized repository.
 - MLflow requires a database to store details(metrics, parameters etc) of your entire experiments.
 
### 2. Loading Data Sets and setting up the MLflow Server
  - ```mlflow server --backend-store-uri='sqlite:///database/mlflow_v01.db' --default-artifact-root="/home/mlruns/" --port=6006 --host=0.0.0.0```
 - **--backend-store-uri** defined the database file path, a
 - **--default-artifact-root** defined the path of the mlruns folder that was going to be used
 - MLflow primarily kept track of the following:
   - **Runs**: A run is a collection of parameters, metrics, labels, and artifacts related to the training process of the machine learning model.
   - **Experiments**: This is where the details of the different runs are logged, for example, the start time, run, duration, etc. Also, you can compare different runs.
   - **Models**: This is where you can keep track of good models. For example, if you run 100 experiments and get five good candidate models, then these candidate models can be pushed here. 
   - `mlflow.set_tracking_uri(‘http://0.0.0.0:6006’)` to let the notebook know the location where our MLflow server was running.
### 3. PyCaret - Introduction and Setup
 - The [PyCaret](https://pycaret.readthedocs.io/en/stable/), library can be used as an approachable alternative hereby reducing the number of lines of code, libraries, and tasks required to build models.
 - By default, PyCaret supports six different libraries/modules that can be used according to the problem statement you are trying to solve
  ![Different functions of PyCaret at each stage](https://imgur.com/VzJg5vm.png)
   - setup() function in PyCaret initialises the environment and creates the transformation pipeline to prepare the data for modelling and deployment.
     - the column names given in ignore_features are ignored during the model training process, n_jobs defines the number of jobs to run in parallel, 
     - PyCaret’s compare_models function only does the comparison of models and gives you the result showing the values for different metrics. It does not give you any model object.
   - get_config function
   - **get_transformation_from_pipleine** function provides us the transformation pipeline being used and helps us understand the steps being performed
   - **compare_models** : compare_models function only does the comparison of models and gives you the result showing the values for different metrics. It does not give you any model object.
   - The different parameters, like CPU Jobs, Categorical Features, etc., and the metrics are stored in the SQLite database.
### 4. PyCaret - Model Creation and Interpretation
### 5. Session Summary
# 4. Experimenting with Data and Model using MLflow
## 1. Experimenting Data and Models with MLflow - III
### 1. Module Overview
 ![Metrics Value sheet](https://i.imgur.com/Or2oK9Q.png)
### 2. Session Overview
### 3. Processing Members Data
 - filled all the missing values
 - label encoding ex: gender column as {‘male’: 0, ‘female’: 1, ‘others’: 2}.
 - Aggregation - calculated the average of the bd column and stored the result in the average variable
### 4. Featuring Transactions Data
 - we applied different aggregation techniques on each column to generate additional features that will be helpful in the model-building process. For example, you calculated the ‘mean’ for the plan_list_price column to know the average amount each user was charged.
### 5. Featuring User_logs Data
 - two new features in the user_logs dataset. These are as follows:
login_frequency: It tells the number of times the user has used the platform in a given period of time. Here, it is expected that the user who is engaged with the platform has less propensity to churn.
last_login: It tells us the last login time of the user. A user who is not active recently has a higher propensity to churn.
### 6. Session Summary
## 2. Experimenting Data and Models with MLflow - IV
### 1. Loading Datasets and Comparing Different Models
 - pyCaret setup function. This function basically initialises an environment in PyCaret and takes different parameters.
   - the two **mandatory parameters** required by this function are a **dataframe** and the **target** column
   - **fold_shuffle** parameter enables the data sets to be shuffled before the split is made in cross-validation
   - **ignore_low_varaiance** is used to remove all the columns with insignificant variances from the data
   - log_experiment argument takes boolean values and when it is set to True, all the experiments are logged in the MLflow UI.
   - experiment_name argument defines the name of the experiment you want to log.
   - **the parameter fix_imbalance** : informs PyCaret to handle the imbalances present in the data sets. This function internally uses the SMOTE technique. 
      - SMOTE basically stands for Synthetic Minority Over-Sampling Technique. It handles the imbalances present in a data set by creating synthetic data points
   - different parameters that the setup function takes [here](https://pycaret.readthedocs.io/en/stable/api/classification.html)
 - compare_models function. The top three models you got here as a result are the same as the top three models you got as a result in the previous module, which are ‘lightbgm’, ‘xgboost’ and ‘rf’.

### 2. Registering and Creating Models
 - models can be also moved into different stages such as Staging, Production and Archived.
 - one important point to consider is that it is often not only the accuracy of the model that you should consider. You want a model which is less complicated (i.e., simpler)
 - To register any model in MLflow, you must go to the MLflow UI and register it manually.
 - create_model function provides details specific to each cross-validation fold for a particular model.
 - create_model function does not provide us with the mean and standard deviation values for different metrics specific to each particular fold.
  - compare_model function does not provide a reference(pointer) to any model object.
### 3. Tuning Models in PyCaret
 - Any model that you create using the  create_models function is trained using the default hyperparameters. If you want to customise the hyperparameter tuning process, you can use the tune_model function. This function automatically tunes the hyperparameters of a model on a pre-defined search space and scores it with stratified cross-validation. The output prints a scoring grid that shows Accuracy, AUC, Recall, Precision, F1, and Kappa by fold.
 - This function tune_model was passed with different parameters:
   - **estimator**: The name of the model object to be tuned
   - **folds**: The number of cross-validation folds to be applied
   - **optimize**: The metric value to be optimised
   - **choose_better**: Takes two values - True or False. If the value is True, then the returned object is better performed for the metric value passed in the optimise parameter.
   - **return_tuner**: Takes two values - True or False. If the value is True, then the tuner object is returned.
 - The ‘scikit-optimize’ search library uses Bayesian search by default.
 - To change the search strategy, the search_algorithm parameter is used.
### 4. Session Summary
# 5. Automating Machine Learning Workflows
## 1. Introduction to automation using Airflow
### 1. Introduction to Automation
 - When should you automate?
   - We should automate whenever the following conditions are met:
     - Repetitive: The process that we are trying to automate is repetitive.
     - Non-unique: The process must be the same every time. If the process changes every time, we cannot automate it.
 - What are the advantages of automation?
   - Streamlined process
   - Reduced errors
   - Reduced costs      
 - What are the types of automation in software engineering?
   - **Schedule-based automation**: Schedule-based automation allows us to automatically trigger a process at a fixed interval of time irrespective of external factors. An example of this would be an Amazon user getting emails daily about the offers applicable on products on that particular day.
   - **Event-based automation**: Event-based automation allows us to automatically trigger a process based on some external factors. An example of this would be an Amazon user getting emails to reset a password whenever the user forgets their password and clicks on “forgot password” while logging into their account.
### 2. Introduction to Apache Airflow
 - Apache Airflow is a versatile tool using which you can:
   - **Create pipelines**: Using Apache Airflow, you can create complex pipelines easily. In the upcoming segments, you will learn that you can create pipelines using tasks and dependencies. These tasks and dependencies when put together in an acyclic manner form directed acyclic graphs.
   - **Manage pipelines**: Using Apache Airflow, you can easily manage the pipelines created. This means that using Apache Airflow, you can schedule or trigger your pipeline based on some events. Apache Airflow can backfill.  example: There can be the case when you may want to run the DAG for a specified historical period e.g., A data filling DAG is created with start_date 2019-11-21, but another user requires the output data from a month ago i.e., 2019-10-21. In such a case you run your pipeline to get the data for the required date. This process is known as Backfill.  
   - **Monitor pipelines**: Apache Airflow has inbuilt features that help you in monitoring a pipeline’s run. Recall that in order to create a production-level script, you had to include logging and exception handling in our code among other things. In Apache Airflow, you do not have to include these manually. As you will see in the following segments, Apache Airflow automatically creates logs and handles runtime errors by retrying failed tasks. Because of the aforementioned reasons, Apache Airflow is a widely adopted tool in the industry and is used by many well-known companies such as Adobe, Airbnb and Walmart.

### 3. Directed Acyclic Graphs
 - **Tasks**: A DAG is a collection of tasks/nodes. In the following segments, you will learn that each function in our modularised code will constitute a task. In some places, you will find that people call this a node, which is nothing but its mathematical name
 - **Direction/Dependency/Relation**: The arrows in this figure represent direction/dependency. As the name suggests, directed acyclic graphs must have a direction in which tasks are executed.
 - **Acyclicity**:  The most important constraint put on DAGs is acyclicity, meaning that no two tasks must have a cyclic relation. In the figure given above, you can see that tasks are not connected in a cyclic manner.   
### 4. Tasks and Relations
 - **Tasks are the basic units of execution**: You learnt that tasks in Apache Airflow are basic units of execution. Usually, there are multiple tasks in a pipeline, which are executed based on their dependencies once the pipeline is triggered.
 - **Tasks are independent**: Any two tasks in Apache Airflow are independent of each other. A major implication of this is that we cannot pass a huge amount of information between two tasks. Practically, this means that we need to write the output of each task to a database or file and read it from there for the next task. This is the standard way of passing a huge amount of data between two tasks.                                                                              A sample DAG is given below.
 - **Operators act as templates for defining tasks**:In order to define a task in Airflow, you use operators. Operators are essentially templates that take functions/commands as input. You saw that you can construct pipelines with tasks in different languages. This is a major implication of tasks being independent. Tasks being independent means that in a pipeline, we can have one task in, say, Python and another task in, say, Java.
 - Three types of relations between tasks:
   - Upstream: Upstream dependency means that a given task must be completed before the task on which it has an upstream dependency. From the diagram given above, you can see that Task 2.1 needs to be executed before Task 3. This means that Task 2.1 has an upstream dependency on Task 3.
   - Downstream: Downstream dependency means that a given task can only be executed once the task on which it has a downstream dependency is completed. From the diagram, you can see that Task 3 has a downstream dependency on Task 2.1 and Task 2.2. 
   - Branching: Branching dependency means that the task will branch out from a given task. From the diagram, you can see that Task 2.2 has a branching dependency on Task 3 and Task 4.
 - In Airflow, we can use bitwise operators to define relations between tasks. 
   - Downstream relations are defined using >>.
   - Upstream relations are defined using <<.
   - Branching relations are defined using [ ].
### 5. Organising Code 
   ```shell
airflow db init
airflow users create \
    --username upgrad \
    --firstname upgrad \
    --lastname upgrad \
    --role Admin \
    --email upgrad@upgrad.com\
    --password upgrad
mkdir /home/airflow/dags
   ```
 - Keep all our pipeline-related files in the ‘dags’ folder, which is present in the ‘airflow’ folder, else your dag will not be recognised by
 - import Python files in the following manner `from dir_name.file_name import *` Only then will the code work with Airflow, else it will throw an import error saying that the module is not found


### 7. Defining the Pipeline
  ```shell
default_args = {
    'owner': 'airflow',
    'start_date': datetime(2022,7,30),
    'retries' : 1,
    'retry_delay' : timedelta(seconds=30)
}
   ```
 - **owner**: This is the name of the owner of the pipeline. It can be the name of the company or organisation. We have randomly set this argument to ‘airflow’.
 - **start_date**: This is the date from which the scheduling of the pipeline needs to be started. If the start date is a past date, then Airflow will automatically run the pipeline for the previous dates. This is called catchup
 - **retries**: This is the number of times a particular task is to be retried once it fails. This argument needs to be a whole number. In our case, we have instructed Airflow to retry failed tasks just once. This is similar to exception handling that you learnt about in the previous modules.
 - **retry_delay**: This is the duration to wait before retrying a failed task. We have instructed Airflow to wait five minutes before retrying a failed task.

 - To create instance of a dag
  ```shell
ML_inference_dag = DAG(
          dag_id = 'Heart_Disease_ML_dag',
          default_args = default_args,
          description = 'Dag to run inferences on predictions of heart disease patients',
          schedule_interval = '@hourly'
)
  ```
 - **dag_id**: It is a unique identifier associated with every DAG in Airflow. It is essentially the name of the DAG. An important point to note is that there should not be any whitespces in the DAG’s ID.                                                                                                                                                 
 - **default_args**: These are a set of arguments that configure a DAG. Here, we will pass the arguments that we defined earlier in the default_args dictionary.
 - **description**: This is a brief description of what your DAG does.
 - **schedule_interval**: This specifies the interval at which your DAG will be triggered. We can trigger our DAGs hourly, daily, weekly, monthly or yearly. In our case, we have instructed Airflow to trigger our DAG hourly, as we are getting new inference data hourly.
### 6. Modifying Inference Code
### 8. Defining Tasks and Relation 
 - Arguments for defining a task
```shell
load_task = PythonOperator(
            task_id = 'load_task',
            python_callable = get_inference_data,
            dag = ML_inference_dag)
```
 - **task_id**: This is a unique identifier for a task. Essentially, this is the name of the task. Here, we have used ‘load_task’ as our task_id.
 - **python_callable**: This argument takes in the Python function that the task will execute. Since we are using a Python operator, we need to pass in the python function. This is the same function that is present in utils.py.
 - **dag**: This is the name of the DAG instance in which we will add this task. Recall that we used the following snippet to instantiate our DAG.
 - We can set TaskB to downstream of TaskA using TaskA.set_downstream(TaskB).
 - We can set TaskB to downstream of TaskA using TaskB.set_upstream(TaskA). This is the same as setting TaskA upstream to TaskB.
 - We can also set a downstream relation using the ‘>>’ operator and an upstream relation using the ‘<<’ operator.
### 9. Code debugging and Sanity Checks
 - A list of sanity checks that should be performed before finalising the pipeline
   | Check | Airflow Command |
   |-------| ----------------|
   |Whether our DAG is showing up in the list of all dags in Airflow. NOTE: When you run the given command many DAGs will be listed. These DAGs are sample DAGs provided by default in Airflow. | `airflow dags list` |
   |Whether the DAG has all the tasks that we defined | `airflow task list <dag_id>` |
   |Whether the relationship between the tasks defined in the DAG is proper | `airflow task list <dag_id> -tree` |
   |Whether the individual tasks are running properly | `airflow tasks test <dag_id> <task_id> <date>` |
   |Initiates the scheduler in airflow that takes care of scheduling all the pipelines| `airflow scheduler` |
   |get a GUI for airflow |  `airflow webserver --port <port number(6006/6007/6008/6009)>` |
### 10. Navigating Airflow's UI
 - Airflow’s UI
   - **Grid**: Status of all the executed and running tasks
   - **Graph**: View DAG in the form of graph
   - **Calendar**: Schedule for the DAG
   - **Code**: Code where we defined the tasks and relations. Note that the code that we see is not editable
### 11. Airflow's Architecture and Usescases
 - Commands sequence
  ```shell
  airflow db init
  airflow scheduler 
  airflow webserver
  ```
### 12. Session Summary
## 2. Automating Data Pipeline With Airflow
### 1. Initialising Airflow Server 
 - create a user to access the Airflow database
 ```shell
airflow users create --username upgrad --firstname upgrad --lastname upgrad --role Admin --email spiderman@superhero.org --password admin
 ```

### 2. Understanding Data Pipeline - I
 - The movement of data is not a good practice in Airflow. Therefore, you can see that for each task, we are writing the output to a database first and then for the next task, reading the same output from the database.
 ```shell
default_arguments = {
    'owner': 'upGrad',
    'depends_on_past': False,
    'start_date': days_ago(2),
    'email': ['airflow@upgrad.com'],
    'email_on_failure': False,
    'email_on_retry': True,
    'retries': 2,
    'retry_delay': timedelta(minutes=5),
}
 ```
 - It defines a common set of parameters inherited by all the tasks
 - An email is sent to the email ID specified by the ‘email’ parameter if any task fails and a retry happens.
### 3. Understanding Data Pipeline - II
 ```shell
op_process_members = PythonOperator(task_id='process_members', 
                     python_callable=utils.get_membership_data_transform,
                     op_kwargs={'db_path': db_path, 'db_file_name': db_file_name,
                     'drfit_db_name':drfit_db_name},
                     dag=dag)
op_merge = PythonOperator(task_id='merge_data',
                     python_callable=utils.get_final_data_merge,
                     op_kwargs={'db_path': db_path, 'db_file_name': db_file_name,
                     'drfit_db_name':drfit_db_name},
                     dag=dag)
op_process_data = PythonOperator(task_id='data_preparation', 
                     python_callable=utils.get_data_prepared_for_modeling,
                     op_kwargs={'db_path': db_path,
                     'db_file_name': db_file_name,
                     'drfit_db_name':drfit_db_name,
                     'date_columns':date_columns,
                      'date_transformation':date_transformation
                     },
                     dag=dag)
EmailOperator( task_id='send_email', 
                     to='***@gmail.com', 
                     subject='Data Pipeline Execution Finished', 
                      html_content=f"The execution of data pipeline is finished @ {timestamp}. Check Airflow Logs for more details or check SQLite Backend for Transformed Data", 
                     dag=dag)
 ```
### 4. Executing the Data Pipeline and Checking Logs 
 - following can be seen on the AIrflow UI
  - List of DAGs and logs of a DAG run
  - Graphical view showing the flow of task execution
  - Time taken by a task to perform its execution
 - order for the building the op_process_data operator.
   - Check the process flags
   - Load the final dataset(final_features_v01) from the database
   - Drop the highly correlated features
   - Extract the date features from all the date type columns
   - Scale the numerical features using Standard Scaler
   - Merge the features
   - Extract X and y from the merged data and save it in the database
# 6. Building Continuous Learning Infrastructure
## 1. Automating Production Pipelines With Airflow
### 1. Module Overview
 - But why do we even need model building and inference pipelines?
   - The model in production needs to handle all the variations in the incoming data in order to serve the end user continuously. However, there are situations where the model may perform worse and directly affect the business because of inaccurate predictions. During such instances, you need an automated model pipeline that can train the model with the additional/new data so that it can learn the new variations in the distribution of data. 
### 2. Automating the Model Building Pipeline
 - There are two pipelines present in the ml_pipeline category which you will be learning about.  These are the **model building pipeline** and **inference pipeline**.
 - model building pipeline = data pipeline + op_model_training_with_tuning
   - The reason for having similar tasks is that the model pipeline builds the machine learning model on the processed data (i.e., data on which various transformations and feature engineering are applied), which comes from the data pipeline
 - pipeline_model_building.py
   - Imported the required libraries and called the module_from_file function to load the utils.py file.
   - Defined the name of the experiment in a variable called ‘experiment_name’. 
   - Called the mlflow.set_tracking_uri function to tell MLflow the location/URL of the server where it is running or has been initiated. The URL of this server is stored in the ‘mlflow_tracking_uri’ variable.
   - Note: The variables such as ‘experiment_name’ and ‘mflow_tracking_uri’ along with other variables are defined in the file ‘constants_model_building.py’ 
   - Defined a try-except block, in which you called the logger.info method and mlflow.create_experiment function, respectively. The logger.info method logs a simple message stating that the experiment has been created, whereas the mlflow.create_experiment function creates an experiment with a name passed as an argument. Recall that in your case, you created an experiment with the name defined by the ‘experiment_name’ variable (which you had defined earlier). However, if there is any exception, then the code goes to the 'else' block.
   - Called the mlflow.set_experiment function to set the experiment to 'active' in the environment. 
   - Now, what is the difference between the mlflow.set_experiment and mlflow.create_experiment functions? The mlflow.create_experiment function creates an experiment and returns its ID. Let’s say you created an experiment named ‘new_experiment’. Now, to create a run under this experiment, you need to pass its ID to the mlflow.start_run function (which you will learn shortly). Now, the mlflow.set_experiment basically sets an experiment to active, and if no argument is passed to the mlflow.start_run function, then all the runs are launched under this experiment. If the experiment does not exist, then the mlflow.set_experiment function first creates it and then sets it to active. 
   - Defined a DAG with the same parameters as the data pipeline except for the 'tag' argument. This time, the value that you passed to the tag parameter was ‘ml_pipeline’.
   - Defined the **op_model_training_with_tuning** task. The different parameters passed to this function are as follows:
     - task_id: ‘Model_Training_hpTuning’
     - python_callable: get_train_model_hptune() function, which is defined in utils.py
     - op_kwargs: {'db_path': db_path, 'db_file_name': db_file_name, 'drfit_db_name':drfit_db_name}
     - dag: the DAG object that you created
 - get_train_model_hptune() function 
   - This function takes three arguments – db_path, db_file_name and drfit_db_name – and performs hyperparameter tuning for the lightbgm (lgbm) model.
   - The function starts by establishing a connection with the database. It then reads the X (features) and y (target variable) from the X and y tables respectively. It then calls the train_test_split function over X and y, and divides them into X_train, X_test, y_train and y_test respectively.
   - The function then creates indices of categories and stores them in the ‘index_of_categories’ variable. This is done so that the lgbm can perform the conversion of category columns into numerical ones.
   - Then, it calls the StratifiedKFold function, which first generates the train/test indices and then uses these indices to split X and y into train and test dataframes, respectively. 
   - Then, it defines various grid (learning_rate, objective etc) and model (objective, num_boost_round etc) parameters.
After defining the grid and model parameters, it creates an LGBMClassifier object and sets model parameters using the set_params function.
   - Then, it calls a BayesSearchCV function and creates a search object. Using this search object, it tries to fit on the estimator (mode passed) with randomly drawn parameters and stores the best model and the best score, respectively.
   - Then, it runs a loop over the grid parameters dictionary (defined earlier) and prints their values for the best model. 
 - The  get_train_model_hptune() function 
   - uses the mlflow.start_run function to start a new run under a particular experiment. If no experiment name is passed to the mlflow.start_run function as an argument, it uses the experiment which has been set active by the mlflow.set_experiment function.
   - Then, it calls the predict method over the best_model (estimator) and stores the result in the ‘y_pred’ variable.
   - Then, it calls the mlflow.sklearn.log_model function to log the model at a specific path defined by the argument artifact_path.
   - Then, it calls the mlflow.log_param function over the grid parameters dictionary and logs the hyperparameters.
   - Then, it calculates different metrics, such as accuracy, precision, recall etc. and logs them using the mlflow.log_metric function.
   - All the parameters, metrics and artifacts that get_train_model_hptune() logs can be checked on the MLflow dashboard.
 - mlflow.create_experiments only creates an experiment, whereas mlflow.set_experiment sets an experiment to active, and if the experiment does not exist, then it first creates it and then sets it to active. Now, if no experiment ID is passed to the mlflow.start_run function, then it uses the experiment which has been set to active by mlflow.set_experimen
### 3. Automating the Model Inference Pipeline
 - If process flags for Prediction is 1(ON)
   - Called the mlflow.set_tracking_uri() function to inform MLflow of the location/URL of the server where it is running or has been initiated
   - The URL of this server is stored in the ‘mlflow_tracking_uri’ variable.
   - Note: The variables such as ‘experiment_name’ and ‘mflow_tracking_uri’, along with other variables, are defined in the file ‘constants_model_building.py’. 
   - Loaded the model using mlflow.sklearn.load_model() and the path given in the ‘ml_flow_model_path’ variable (present in the constants file)
   - Loaded the test data and apply the .predict() and .predict_proba() methods to generate the predictions and their probabilities, respectively
   - Mapped their index with their respective msno to accurately track each member ID and their predictions. This is done through column index_msno_mapping from the test data. 
   - Once all the columns were merged, you stored the final predictions in the database for further analysis
### 3. Summary

 - Model Building Pipeline
   - You learnt about the different tasks(operators) present in the model buulding pipeline. They are mainly the same as the tasks of the data pipeline, except for one task. The reason for having similar tasks is because of the fact that the model pipeline builds the machine learning model on the processed data (i.e., data on which various transformations and feature engineering are applied), which comes from the data pipeline. The new task which has been added to the model pipeline is op_model_training_with_tuning.
   - The op_model_training_with_tuning task, calls the get_train_model_hptune() function as the python_callable argument to perform the model tuning operation.
   - The  get_train_model_hptune()  function uses the mlflow.start_run function to start a new run under a particular experiment. If no experiment name is passed to the mlflow.start_run function as an argument, it uses the experiment which has been set active by the mlflow.set_experiment function.
   - The function calls the predict method over the best_model (estimator) and stores the result in the ‘y_pred’ variable.
Once the prediction is generated, it calls the mlflow.sklearn.log_model function to log the model at a specific path defined by the argument artifact_path.
   - After logging the model, the function calls the mlflow.log_param function over the grid parameters dictionary and logs the hyperparameters.
   - Then, it calculates different metrics, such as accuracy, precision, recall etc. and logs them using the mlflow.log_metric function.
All the parameters, metrics and artifacts that get_train_model_hptune() logs can be checked on the MLflow dashboard.
 

 - Model Inference Pipeline
   - Once you have built this pipeline, the next step is to use the trained model for serving the predictions to the end user. This will be the model inference pipeline and the active pipeline for your entire ML system.
   -  The model inference pipeline extracts the trained model from the path given in the 'ml_flow_model_path' variable (present in the constants file). Once loaded, the pipeline will use the trained model to serve the predictions through the operator op_predict_data, which calls the get_predict() function to generate the predictions for the batch input data. 
   - The get_predict() function loads the model using mlflow.sklearn.load_model() and the path given in the ‘ml_flow_model_path’ variable (present in the constants file).
   - Once the model is loaded, it applies the .predict() and .predict_proba() methods on the input data to generate the predictions and their probabilities, respectively.
   - The function maps the generated predictions with the user ids and stores the resulting data in the database for further analysis.
## 2. Automating Model Monitoring Pipeline With Airflow
### 1. Session Overview
 - What is the need for a model monitoring pipeline?
   - A business needs to serve the input data with accurate predictions; otherwise, its revenue will be largely affected
### 2. Automating a Model Monitoring Pipeline: Part I 
 - there are four pipelines in the production environment:
   1. Data_End2End_Processing
   2. Model_Building_pipeline
   3. Inference
   4. Drift_pipeline (Model Monitoring pipeline)
 - Drift pipeline performs the following actions
   - If the level of the drift is below the primary threshold, then no action is needed, considering that the model will be able to handle the minor deviations in the incoming data.
   - If the level of the drift is between the primary and secondary thresholds, the model will not be able to accurately predict on the new data. In such a situation, the drift pipeline should train the model again on the new data to learn the recent data distribution. 
   - If the level of the drift is between the secondary and tertiary thresholds, the model’s performance will worsen further. However, it is still not advisable to throw away the deployed model. Rather than training a new model, you can tune the model on the new data to learn the data distribution better.
   - If the level of the drift is beyond the tertiary threshold, then the deviation in the data is beyond the understanding of the current model. In this case, you have to go back to the development environment and perform the model experimentation to find another model that fits on the new data.
### 3. Automating a Model Monitoring Pipeline: Part II 
 - Run MLflow server on a terminal
 ```shell
mlflow server --backend-store-uri='sqlite:///database/mlflow_v01.db' --default-artifact-root="/home/mlruns/" --port=6006 --host=0.0.0.0
 ```
 - Run Airflow server on another terminal
 ```shell
airflow webserver --port 6007
 ```
 - Once the webserver is connected, run the scheduler on a separate terminal
 ```shell
airflow scheduler 
 ```
 - Once all the servers for MLflow and Airflow is connected, run the following command to open the Streamlit web page
 ```shell
streamlit run /home/dashboard/main.py --server.port 6008
 ```
### 4. Creating a visualisation dashboard using Streamlit
### 5. Session Summary
# 7. Application of DL in NLP - I
## 1. Introduction to Machine Translation
### 1. Introduction to the Module
 - Advanced NLP topics
   - Building Neural Machine Translation using Attention Mechanisms
   - Fine-tuning advanced language models such as Transformers 
   - Creating an end-to-end pipeline in AWS Sagemaker for NLP use case of Automatic Ticket Classification 
   - Assignment: Create an end-to-end pipeline in AWS Sagemaker for another NLP use case of NER in the healthcare dataset
 - Language translation has become an important tool to connect us to different parts of the world. With the progress of digitalisation, the internet has become more accessible across geographies and language translation play a key role in breaking the language barriers
 - Tech giants like Google, Microsoft and Facebook are integrating their applications with machine translation to make the user experience better and help cater to a wider audience
 - This topic consists of two sessions. The first session deals with the understanding of machine translation and sequence to sequence models. The second session introduces the concept of attention and how it helps in building a better translation model. 
 - The entire topic can be segregated into the following sub topics:
   - Evolution of machine translation
   - Traditional sequence to sequence models
   - Attention-based sequence to sequence models
### 2. Evolution of Machine Translation
 - With the help of machine translation, we can remove this barrier between different languages and have seamless communication between two people from different parts of the globe.
 - Mapping an input sentence present in one language to a sentence in another language is called machine translation. 
 - In 1949, **Warren Weaver** gave the idea of language translation using machines. To perform translation, all the linguistic relationship between the source and the target language was studied. This kind of translation was called **Rule-Based Machine Translation (RBMT)** as it was based on dictionaries and grammar.
 - Integrating statistical models helped get the job done by finding the statistically most likely translation for use. This kind of approach, known as **Statistical Machine Translation (SMT)**, performed better than RBMT and was used across the 1990s. 
 - With the development of neural-based language models by **Yoshua Bengio**, it was understood that the neural networks-based model could perform better in understanding languages. His work laid the foundation for using neural networks in machine translation.
 - In 2014, Sutskever et al. and Cho et al. developed a model known as **sequence to sequence (seq2seq)** for the task of Neural Machine Translation(NMT). This model used **long short-term memory (LSTM)** for both encoder and decoder, which together framed end-to-end learning of the model. As an encoder, LSTM maps the input sequence to a vector of fixed dimensions. This vector is then propagated to the decoder as a context. Using this context vector, another LSTM decodes a target sequence which forms the translation. 
### 3. Understanding the Encoder-Decoder Architecture
 -  The entire information acts as the context for this new class 
 - Sequence-to-sequence (seq2seq) model follows an encoder-decoder architecture, where it is made up of two RNN’s. Both the encoder & decoder consists of a series of RNN cells where each layer’s output is the input to the next layer. 
 ![Encoder-decoder](https://i.imgur.com/c1jvl1s.png)

 - A language model estimates the unconditional probability of a sequence $p(y_{t}|y_{t-1})$  but a seq-2-seq model estimates the conditional probability $p(y_{t}|y_{t-1} , x)$ of a sequence given a source. 
 - To understand the decoding process, let's assume that the input sentence is represented by $(x_{1},x_{2},....,x_{n})$ , and the target is represented by $(y_{1},y_{2},....,y_{n})$. At a timestep t, the model produces a probability distribution $p(*|y_{1},y_{2},...,y_{t-1},x_{1},x_{2},....,x_{n})$
 ![Decoder-probability](https://i.imgur.com/UoZwbTL.gif)
 - You must have noticed that once the input tokens are read by the encoder, we pass a special token to the encoder `<stop>/<end>`. This token indicates the encoder to stop encoding and pass the last layer’s hidden state to the decoder. The special token can be named as `<eos>` (end of sentence) or anything else as it is just an indicator for the model’s convenience. 
 - Along with the context vector, the decoder receives a special token as well. In this case, the `<start>/<sos>` (start of sentence) token indicates the model to start decoding. Once it has provided the relevant translation, it will generate an `<end>/<eos>` token indicating the end of the target sentence.
### 4. Requirements of NMT Architecture
 - To produce an efficient translation, the architecture should be robust enough to handle the variable length of the input sentence and the output sentence. It should be able to understand the subject, object and action present in the sentence to produce the best translation.
 - A good NMT model should have the following characteristics to produce a good translation for an input sentence:
   - **It should handle sequences of variable length:** The output of the NMT model should not be dependent on the input length such that any length input can be passed in and any length output can be generated. 
   - **It should be able to maintain the correct information**: While providing translation, the decoder should maintain the syntactic as well as the semantic information as stated in the input sequence, else the meaning may change entirely.
   - **It should share parameters across the sequences**: To train the entire seq2seq model, all the parameters should be shared such that during the backpropagation, both the encoder and the decoder could be trained simultaneously. 
   - **It should track long-term dependencies**: It should be able to remember information over long time periods.
 - for a word that appears at the end of a long sentence and to be dependent by a word placed at the beginning of the sentence is called **long-term dependency**
 - long, short-term memory network, or the LSTM. LSTMs have proven to be so effective that they have almost replaced vanilla RNNs.
 - With the introduction of different **gating mechanisms and explicit memory**, the LSTM memory can be updated or deleted such that only the relevant part of the information is kept at all times. This mechanism **controls the problem of exploding/vanishing gradients** and, thus, helps in capturing/retaining information about long-term dependencies.
 ![LSTM Architecture](https://i.imgur.com/Fih0YIc.png)
 - **Gated recurrent unit (GRU)**, considered as a variation of LSTM, produces equally good results. GRUs by design and training are simpler than LSTM as they also have only two gates compared to its counterpart. This makes it computationally faster as well  and can therefore be used to build bigger models. 
### 5. Model Training and Prediction
 - ![NMT Architecture](https://i.imgur.com/VPIPhEp.png)
   1. The encoder in the NMT model takes in the input sequence and produces a context vector which is the encoded representation of the entire sequence/ sentence. Here, we only keep the hidden state and discard the outputs coming from the encoder RNN. 
   2. It takes in a sequence of embedding vectors produced by the embedding layer from the list of token IDs generated by the pre-processing layer. Along with the special tokens, the input token is processed by each layer of the GRU (the variant of the RNN considered here), where each layer’s outputs are the input sequence to the next layer. The last hidden cell of the encoder serves as the context/conditioning to the decoder.
   3. The decoder, once initialised with the context vector, is a conditional language model which produces an output based on the input it received (`<start>` token). 
   4. Along with the output, the GRU produces a hidden state, which is fed to the next cell. The dense layer placed after the GRU does a linear transformation on the previous output and, thus, you get a list of probability values for all the words present in the vocabulary. The word with the highest probability is selected as the prediction for that timestep.
   5. This predicted word is passed as an input to the next cell of the decoder and thus the GRU repeats the generation. This sequence is continued till we receive the `<end>/<stop>` token at the end, which signifies the end of the translation. 
 - The input sequence to the NMT model needs to be of fixed length and, generally, it is limited to the maximum length of a sentence present in the sample data.
 - The shape of the input data should be of (batch_size, max_length). Therefore, for sentences shorter than the maximum length, paddings (empty tokens) are added to make all sequences in a batch fit a given standard length.
 - | Step | Data |
   |------|------|
   |Tokenized Words | `[ [“<start>”,”Those”,”are”,”sunflowers”,”<end>”], [“<start>”,”Tom”,”bought”,”a”,”new”,”car”,”<end>”],[“<start>”,”Can”,”you”,”please”,”call”,”me”,”tomorrow”,”<end>”]]` |
   |Converting the sentences to respective tokens | [ [2,71,1331,4231,3 ], [2, 73, 8, 3215, 55, 927, 3], [2, 83, 91, 1, 645, 1253, 927, 3], ] |
   |post padding | [ [2,71,1331,4231,3,0,0,0 ], [2, 73, 8, 3215, 55, 927, 3,0], [2, 83, 91, 1, 645, 1253, 927, 3], ] |
 - BLEU (BiLingual Evaluation Understudy) is an evaluation metric for automatically evaluating a machine-translated text. The value of the  BLEU score determines the ‘difference’ between the predicted sentence from the high-quality reference translations and is represented by a value between zero and one
 - In order to capture the quality of the prediction better the BLEU score is taken as a fraction of n-grams in the predicted sentence that appears in the ground truth. You can choose the number of words to be matched for example 1-gram matches or in pairs (2-gram) or triplets (3-grams) or (4-grams). The default BLEU calculates a score for up to 4-grams using uniform weights (thus called BLEU-4)

### 6. Implementing NMT using Tensorflow
 - Data pre-processing steps can be summarised as :
   - Create the tokenized vectors by tokenizing the sentences and stripping the input and output of extra unnecessary characters. This gives us a vocabulary of all of the unique words in the data. Keep the total number of sentences to 70000 for saving memory.
   - Add <sos> (start-of-sentence) and <eos> (end-of-sentence) to each sentences.
   - Create word-to-index and index-to-word mappings.
   - Pad all sequences to be the same length as the longest one.
 - NMT implementation. We have seen that the model works very well for shorter sentences. However, whenever it is fed with longer sentences, the model fails to understand the context and performs poorly.
 - Encoder model:
   - It consists of an Embedding layer([layers.Embedding](https://keras.io/api/layers/core_layers/embedding/)) which creates an embedding vector for each token ID.
   - Once the embeddings are generated the GRU([layers.GRU](https://www.tensorflow.org/api_docs/python/tf/keras/layers/GRU))units processes them to a new sequence .
 - Decoder model:
   - It is initialised with the hidden state from the encoder.
   - The embedding layer present in it creates an embedding vector for the target output. The initial input to the layer will be <sos> tag and in the shape of (batch_size,1) as you are passing one token at each timestep.
   - These vectors are then passed on to GRU units which creates output and hidden state.
   - The hidden state is fed to the next GRU cell and the output is passed the output through a dense layer.
   - Decoder output shape: (batch_size, vocab size) = (64, 22224)
 - Model Training
   - After building all the encoder and decoder models you need to set up the training process for the entire NMT architecture. For this, you have to do the following:
   - Set the optimizer(Adam) & loss object(SparseCategoricalCrossentropy).
   - Create your checkpoint path.
   - Create your training step functions, which will define how the model will be updated for each input/target batch.
- Overall the implementation for the [Model.train_step](https://www.tensorflow.org/api_docs/python/tf/keras/Model#train_step) method is as follows:
   - input_sequence, target_sequence is received as a batch from the training dataset and passed to train_step .
   - Theinput_sequence is fed to the encoder along with the hidden state to produce enc_output and enc_hidden.
   - The decoder is initialised with the enc_hiddenand is employed with teacher forcing where the target is fed as the next input. Therefore the prediction process is looped over the entire target_sequence :
   - The decoder is run one step at a time. Once the predictions are created the loss is calculated for each step/word. 
   - Teacher forcing is applied to change the decoder input to targ[ : , t], which denotes the target word at the timestep present in the batch.
   - The average loss is accumulated(by dividing the loss by sentence length) to calculate the batch_loss.
   - The gradient is calculated using thetape.gradient and all thetrainable_variables (Encoder and Decoder) are updated using the optimizer.  
   - The model is saved at the checkpoint path after every 2 epochs.
 - Model Inference
   - Once the model is trained you need to create a evaluate function to run the model inference.
   - Overall the function is similar to train_step except that the input to the decoder at each time step is the last prediction from the decoder. 
   - The major changes to the function are as follows:
   - The input text is processed first by preprocess_sentence and padded using the keras.preprocessing.sequence.pad_sequences .
   - Once the text is converted to their respective token IDs, the trained decoder will produce a list of predictions (probability scores) for the first word. By taking the argmax of the predictions, the next word is computed and appended to an empty list ‘Result’.
   - This previous prediction, stored in ‘Result’, is then sent as an input to the model in the next timestep. 
   - The entire process is repeated until the model produces an <eos> token, which indicates the end of the prediction process.

### 7. Summary
 - Traditional NMT model
   - Sequence-to-sequence (seq2seq) model follows an encoder-decoder architecture, where it is made up of two RNN’s. Both the encoder & decoder consists of a series of RNN cells where each layer’s output is the input to the next layer. 
 - Here’s the process followed in this architecture:
   - The encoder RNN takes the input sequence and encodes it into a fixed size context vector by reading the input tokens one at a time. 
   - Once all the input tokens are read by the encoder, a special token is passed to the encoder –<stop>/<end>. This token (which can be named anything as its just an indicator for the model) indicates the encoder to stop encoding and pass the last cell’s hidden state to the decoder.
   -  context vector generated by the final cell’s hidden state is then fed to the decoder as the input. 
   - Along with the context vector, the decoder receives a special token –<start>/<sos> (start of sentence) that indicates the model to start decoding. 
   - The decoder RNN uses the context vector to generate the output sequence. The first cell of the decoder is initialised with the hidden state that it received from the encoder. 
   - The decoder acts as a language model and predicts the next word based on the previous prediction and the hidden step passed from the cell at the previous time step.
   - Once the decoder has provided the relevant translation, a special token is generated – <end>/<eos> indicating the end of the target sentence.
## 2. Attention-Based NMT Model
### 1. Intuition to Attention Mechanism
### 2. Mathematics Behind the Attention Model
### 3. Model Training and Prediction
 - the entire process with the attention mechanism once again.
   1. The encoder in the NMT model takes in the input sequence and produces a sequence of encoder output which is then fed to the attention model. Unlike the traditional model, here we keep the encoder output. 
   2. The decoder, once initialised with the hidden state coming from the encoder, produces an output based on the input it received (<start> token) and the context vector generated by the attention model. To generate the context vector, the attention model takes in the encoder output from all timesteps and the decoder’s hidden state. The resulting context vector captures the relevant contextual information from the encoder outputs for the  step of the decoder. 
    - The attention model’s inputs are as follows:
      - Decoder’s hidden state: represented by query.
      - Outputs of the encoder: represented by value.
      - NOTE: The encoder output is a transformation of the hidden state. Therefore, it can be replaced as a value to the attention model. 
   3. Once the context vector is generated, it is then concatenated with the output from the embedding layer. This concatenated result is fed to the GRU layer as input. 
   4. The dense layer placed after the GRU does a linear transformation on the output and, thus, you get a list of probability values for all the words present in the vocabulary. The word with the highest probability is selected as the prediction for that timestep.
   5. For the next word, the hidden state generated by the GRU is fed to the attention model along with the encoder outputs. Based on this new decoder’s state, a new context vector is generated.
   6. To the next cell of the decoder, the previous word is passed as an input along with the updated context vector. Based on these inputs, the GRU repeats the generation. This sequence is continued till we receive the <end>/<stop> token at the end, which signifies the end of the translation. 
 - the prediction of the words by the model is done by finding out the probabilities of different words in the vocabulary. This is done by the following methods:

   - **Greedy search**: This method calculates the probability of the words according to their occurrence in the vocabulary. It takes the sample of the words, finds the probability of each of the words and then outputs the word with the highest probability. This makes the computational speed of the model fast, but the accuracy might not be up to the mark. 
   - **Beam search**: The alternative for greedy search is beam search. In beam search, the model finds the k most likely words instead of selecting a single word and these k words are passed onto the next timestep. It works on the breadth-first search algorithm.
### 4. Implementing Attention-Based NMT using Tensorflow
### 5. Summary
## 3. Custom Model Building in Tensorflow
### 1. Introduction
### 2. Sequential vs Functional API
### 3. Model Subclassing
### 4. Building Custom Models
### 5. Building Custom Layers
### 6. Building Datasets
### 7. Building Custom Training Loop
### 8. Summary
# 8. Application of DL in NLP - II
## 1. Introduction to Transformers
### 1. Introduction to the Module
### 2. The Birth of Transformers
### 3. Understanding the Encoder-Decoder
 - any input fed into an encoder undergoes the following steps:
   - A given input sequence (“a black dog on blue mat”) is converted into its respective tokens(‘a’, ‘black’, ‘dog’, ‘on’, ‘blue’, ‘mat’).
   - Each token is then translated into its respective numerical representations using a tokenizer, which is then passed on to the embedding layer. 
   - The input embedding layer generates meaningful embeddings of dimension 512 for each token. For example, if the shape of the input tokens is 4*1, then the input embedding layer converts the entire input into the shape of 4*512 (1 vector of size 512 for each token). 
Words of a similar family have similar embeddings. Therefore, if we get the words ‘blue’ and ‘black’, their embeddings should be similar.       
   - However, the same would not be the case for the words ‘black’ and ‘on’.
### 4. Self-Attention in a Transformers
### 5. Multi-Head Attention
### 6. Pointwise Feed-forward Network
### 7. Understanding the Decoder
### 8. Variants of Transformers
 - you can categorise the variants into three different categories:
   - Autoregressive models
     - They correspond to the decoder of the original transformer model.
     - They are pre-trained on the classic language modelling task: such as next word prediction. 
     - Their most natural application is text generation, e.g., the GPT family.
   - Autoencoding models
      - They correspond to the encoder of the original transformer model. 
      - They are pre-trained by masking the input tokens and training the model to reconstruct the original sentence. 
      -  Their most natural application is sentence classification or token classification, e.g., the BERT family.
    - Sequence-to-sequence models 
      - They use both the encoder and the decoder of the original transformer.
      - Their most natural applications are translation, summarisation and question answering. 
      - The original transformer model is an example of such a model (only for translation). Other examples include T5, BART, etc.

### 9. Summary
## 2. Fine-Tuning Transformers
### 1. Introduction to the Session
### 2. Introduction to the Pipelines()
### 3. Exploring the Tokenization Pipelines
### 4. Fine-Tuning BERT Model - Part1
### 5. Fine-Tuning BERT Model - Part2
### 6. Summary