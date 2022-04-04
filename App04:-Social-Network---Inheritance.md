## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The user can:-
1. Add a message Post to the list of posts.
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/Tests/test_1.1.png)
2. Add a photo or image Post to the list of posts.
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/Tests/test_1.2.png)
3. Display all the posts with their comments and likes
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/Tests/test_3.png)
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/Tests/test_5.png)
6. Remove a particular post.
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/Tests/test_6.png)
7. Add comments to a particular post.
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/Tests/test_7.1.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/Tests/test_7.2.png)
8. Like and unlike a particular post.

![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/Tests/test_8.png)
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database

## Screenshots
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/screenshot1.png)
![Screenshot](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/screenshot2.png)

## Design
### UML: Use Case Diagram (16 marks)
![Class Diagram](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/uml.png)
### UML: Class Diagram (14 marks)
![Class Diagram](https://github.com/tomas-ribeiro-pinto/CO453_ApplicationProgramming/blob/master/ConsoleAppProject/App04/Screenshots/class_diagram.png)
## Testing (18 marks)
## Evaluation (10 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Join Photos and Messages into only one Posts List
2. Create a login portal to implement posts only published by users.
3. The application is ready to add an edit Posts and delete comments button.
4. Comments should be associated with a user.
5. Add a image uploader for photos.

