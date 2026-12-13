LibraryManager
Clarc Dawson C. Yap-G7

Description

Features

- Organize books and magazines through a table interface that allows users to add new records, modify existing information, remove items, search for specific entries, and clear search filters.
- Monitor the borrowing and returning process by updating each item's availability and recording the name of its borrower.
- Provide input validation to ensure that required fields are completed and year entries contain valid numeric values. The system also displays warning messages whenever incorrect information is entered or an action is attempted without selecting an item.
- Support CSV file importing and exporting through the File menu, provide an option to exit the application, and allow users to arrange records by clicking the table column headers.

How to Run

1. Open the project folder using IntelliJ IDEA and make sure the appropriate Java Development Kit (JDK) is selected in the project configuration.
2. Run `LibraryConsoleTest` to check whether the Library class and its methods are functioning properly through the console.
3. After testing, execute `MainFrame` to launch the graphical application, where you can explore and use its different features.

Reflections

Working on this Personal Library Manager gave me a better understanding of how object-oriented programming concepts can be applied in an actual Java Swing application. Throughout the development process, I experienced several challenges, particularly when connecting the program's functionality to its graphical interface. One of the things that required extra effort was deciding how and where to implement proper input validation to make sure the application could handle incorrect entries appropriately.

Another challenging part was managing the JTable, especially when using its sorting and filtering features. I discovered that the selected row could sometimes refer to a different record in the actual data collection. To solve this, I used item IDs to identify the correct records and updated the table model whenever changes were made. I also improved the application's error handling by providing messages for incomplete information, invalid years, and actions performed without selecting an item.

Testing the Library class through console output before developing the graphical interface helped me identify problems earlier. I also learned the importance of CSV file handling and exception management in keeping records accessible and organized. Using Git through IntelliJ IDEA allowed me to monitor my progress and maintain a more organized project throughout development.

Most importantly, this project helped me understand the four main principles of object-oriented programming in a practical way. Encapsulation helped protect data by keeping fields private and controlling how they are accessed. Inheritance made it possible for Book and Magazine to share common properties from LibraryItem. Polymorphism allowed different library items to be managed using a common structure, while abstraction provided essential methods and rules for the system.

Overall, creating this application was a valuable learning experience. Although I encountered difficulties and some parts still needed improvement, completing the project strengthened my programming skills, improved my problem-solving abilities, and gave me more confidence in developing applications using Java.