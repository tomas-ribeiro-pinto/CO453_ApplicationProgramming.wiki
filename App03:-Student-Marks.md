## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram

![App03](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App03/Screenshots/Use%20Case%20Diagram1.jpg)

### UML: Class Diagram 

![App03](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App03/Screenshots/class_diagram.png)

## Testing

### Console Screen Shot

![App03](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App03/Screenshots/screenshot_1.png)
![App03](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App03/Screenshots/screenshot_2.png)

### Web Version

![App03](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App03/Screenshots/screenshot_web_2.png)
![App03](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App03/Screenshots/screenshot_web_1.png)
![App03](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App03/Screenshots/screenshot_web_3.png)

### Results of Unit Testing

![Unit Tests](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App03/Screenshots/Screenshot_tests.png)

## Evaluation
1. Provide a PDF or Excel export button for the user.
2. Add a mobile phone version to mark students on the go
3. The console version does not allow to add students, it should be refactored to add students.
4. Add different student groups, courses and modules.
5. Provide a Login portal for students and teachers that would have different views.