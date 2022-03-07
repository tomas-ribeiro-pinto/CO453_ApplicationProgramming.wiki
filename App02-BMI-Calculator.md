## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
![Activity Diagram](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App02/use_case.jpg)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
![Class Diagram](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App02/class_diagram1.png)   
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App02/Screenshots/screenshot.png)    

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App02/Screenshots/screenshot_web_1.png" width="800" />    
<img src="https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App02/Screenshots/screenshot_web_2.png" width=800" />       
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight | height = 1.625, weight = 45.5 | BMI = 17 | 17.2 |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 | 17.8 |  |
| 03 | Normal min | height = 1.625, weight = 50 | BMI = 18 | 18.9 | BMI is 19 and not 18 |
| 04 | Normal | height = 1.625, weight = 52.3 | BMI = 19 | 19.8 | BMI is 20 and not 19 |
| 05 | Normal max | height = 1.701, weight = 70.5 | BMI = 24 | 24.4 |  |
| 06 | Overweight min | height = 1.625, weight = 72.7 | BMI = 25 | 25.1 |  |
| 07 | Overweight | height = 1.701, weight = 75 | BMI = 25 | 25.9 | BMI is 26 and not 25 |
| 08 | Overweight max | height = 1.701, weight = 68.2 | BMI = 29 | 29.4 |  |
| 09 | Obese min | height = 1.524, weight = 70.5 | BMI = 30 | 30.4 |  |
| 10 | Obese | height = 1.524, weight = 72.7 | BMI = 31 | 31.3 |  |
| 11 | Obese max | height = 1.524, weight = 90.9 | BMI = 39 | 39.1 |  |
| 12 | Extremely Obese min | height = 1.524, weight = 93.2 | BMI = 40 | 40.1 |  |
| 13 | Underweight | height = 64, weight = 100 | BMI = 17 | 17.2 |  |
| 14 | Underweight max | height = 64, weight = 105 | BMI = 18 | 18 |  |
| 15 | Normal min | height = 64, weight = 110 | BMI = 18 | 18.9 | BMI is 19 and not 18 |
| 16 | Normal | height = 64, weight = 115 | BMI = 19 | 19.7 | BMI is 20 and not 19 |
| 17 | Normal max | height = 67, weight = 155 | BMI = 24 | 24.3 |  |
| 18 | Overweight min | height = 67, weight = 160 | BMI = 25 | 25.1 |  |
| 19 | Overweight | height = 67, weight = 165 | BMI = 25 | 25.8 | BMI is 26 and not 26 |
| 20 | Overweight max | height = 60, weight = 150 | BMI = 29 | 29.3 |  |
| 21 | Obese min | height = 60, weight = 155 | BMI = 30 | 30.3 |  |
| 22 | Obese | height = 60, weight = 160 | BMI = 31 | 31.2 |  |
| 23 | Obese max | height = 60, weight = 200 | BMI = 39 | 39.1 |  |
| 24 | Extremely Obese min | height = 60, weight = 205 | BMI = 40 | 40 |  |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. The calculator does not take into consideration sex, age or other factors that might affect BMI.
2. The app could also give an estimate of other indexes like Muscle mass index.
3. The application could also display some of the tips to get a good and healthy lifestyle.
4. The web version allows for negative numbers. There should be added a new validation system.
5. There is only one unit available in the Imperial system. It could have stones and feet as well. Give the user a choice...