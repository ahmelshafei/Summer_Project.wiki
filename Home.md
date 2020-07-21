Welcome to the Summer_Project wiki!

**Instructions for how to manually build the system.**

This software is written in c# and was created using visual studio 2015. To build the program you should be using a windows OS and open it using visual studio. However, if you don't have VS installed no worries.

This project is already built and compiled and you can run the application by:

Either using the windows command line interface (cmd)

1. navigating to the root directory of the project.
2. typing [ cd MyMealPal\bin\Debug ] and then [ start MyMealPal ].

Or by navigating through the folders.

1. opening the root directory of the project through the actual folders.
2. navigate to MyMealPal\bin\Debug and then double click on MyMealPal Application.

**Description Of The Software (User Stories)**

This application is created to help people manage their meals. There are several features in the application that can be used in a daily basis.

Following are the features:

1. **Nutrition Facts**: User can choose the meal he/she wishes to cook from the food recipes saved in the database. Then, by pressing on the view button the nutritional facts, cost, and the Protein:Fats:Carbohydrates ratio, known as [P/F/C], will be displayed.

2. **Recipe/Cooking Steps**: After selecting any food product from the database, user can press on the "Show Recipe" button to read the recipe line.

3. **Pdf file**: After setting up a meal (list of food products), user can press on the file button to create a pdf document that nicely represents the nutritional facts of the meal.


**The Architecture Of The System**

**I. Important Key Points**

In order to understand this software application, you need to know several points.

1. This program uses two main libraries, bytescout.spreadsheet for excel manipulations and itextsharp for pdf manipulations.
2. Database is used in a form of an MS Excel file that is located in the resource file of the project.
3. The database takes information of the ingredients and food recipes in a specific format. This formal is then deciphered using the class DataAnalyst.cs.
4. After knowing the format of the information stored in the database, you can easily add more ingredients, food recipes to the database for the user to use. 

**II. State Diagram**

The state diagram can be found in https://github.com/ahmelshafei/Summer_Project/blob/working_branch/StateDiagram.png. This was generated using the umpleOnline tool. The following is the source code.

class MyMealPal{
  sm{
    ready{
      addButtonPressed -> readyToChoose; 
    }
    readyToChoose{
      trashButtonPressed -> ready;
      cleanButtonPressed -> readyToChooseCategory;
      readyToChooseCategory{
        categoryChosenFromCategoryMenuItem ->  readyToChooseRecipe;
      }
      readyToChooseRecipe{
        recipeChosenFromRecipeMenuItem -> readyToEnterQuantity;
      }
      readyToEnterQuantity{
        quantityEnteredAtQuantityBox -> readyToGenerateMealInformation;
      }
      readyToGenerateMealInformation{
        showRecipeButtonPressed -> recipeDialogOpen;
        viewButtonPressed -> valuesDisplayed;
        fileButtonPressed -> pdfFileCreated;
      }
      recipeDialogOpen{
        closeButtonPressed -> readyToGenerateMealInformation;
      }
      pdfFileCreated{
        closeButtonPressed -> readyToGenerateMealInformation;
      }
      valuesDisplayed {
        after(1) -> readyToChooseCategory;
      }
    }
  } 
}

**Tests**

1. **Choose Category Test:** https://github.com/ahmelshafei/Summer_Project/blob/working_branch/Testing%20Screenshots/Choose%20Category%20Test.PNG
2. **Choose Recipe Test:** 
https://github.com/ahmelshafei/Summer_Project/blob/working_branch/Testing%20Screenshots/Choose%20Recipe%20Test.PNG
3. **Clean Button Test Test:** 
https://github.com/ahmelshafei/Summer_Project/blob/working_branch/Testing%20Screenshots/Clean%20Button%20Test.PNG
4. **Enter Quantity Test:** 
https://github.com/ahmelshafei/Summer_Project/blob/working_branch/Testing%20Screenshots/Enter%20Quantity%20Test.PNG
5. **Pdf File Test:** 
https://github.com/ahmelshafei/Summer_Project/blob/working_branch/Testing%20Screenshots/Pdf%20File%20Test.PNG
6. **Show Recipe Test:** 
https://github.com/ahmelshafei/Summer_Project/blob/working_branch/Testing%20Screenshots/Show%20Recipe%20Test.PNG
7. **Trash Button Test:** 
https://github.com/ahmelshafei/Summer_Project/blob/working_branch/Testing%20Screenshots/Trash%20Button%20Test.PNG
8. **View Button Test:** 
https://github.com/ahmelshafei/Summer_Project/blob/working_branch/Testing%20Screenshots/View%20Button%20Test.PNG