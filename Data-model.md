# Database design

A database management system (DBMS) - **PostgreSQL** - is used for data management. PostgreSQL is a powerful open source object-relational database tool that has been in development for over 30 years.
The web application is developed in the Java programming language, which is object-oriented. In order to link Java classes with database tables, the **Hibernate** object-relational mapping system was used.

**_The following entities were created:_**
1. **User** – for storing user data: the user will have the following fields:
* _Id_ (bigint) is a field for identifying an entry in the table.
* _Full_name_(var(255)) - the full name of the user, since in some countries different forms are accepted, because of this, it is stored in one field.
* _Age_(int) - the user's age.
* _Heigh_(int) - height of the user in centimeters
* _Weight_(int) – the user's weight in kilograms.
* _Gender_(varchar(64)) – gender of the user, on the server side it is an enumeration type in which there are three genders – MALE, FEMALE and OTHER.
* _Role_(varchar(64)) – user role, on the server side it is an enumeration type in which there are two roles – USER and ADMIN.
* _Email_(varchar(255)) – the user's e-mail, it is used for login.
* _Password_(varchar(255)) – the user's password, together with the email, is used to log in to the system.
* _Daily_calories_(int) - the daily calorie rate for the user, which is calculated based on the entered metrics.

2. **Menu** – for saving dishes that will be offered to the user. Fields:
* _Id_(bigint) is a field for identifying an entry in the table.
* _User_id_(bigint) – reference to the user table. Indicates which user this menu is for.
* _Start_date_(date) – date since this menu was created.
* _End_date_(date) – the date before when the menu was created.

3. **Dish** – for storing dishes, contains the following fields:
* _Id_(bigint) is a field for identifying an entry in the table.
* _Name_(varchar(255)) – the name of the dish.
* _Calories_(int) - the number of calories in one hundred grams of food.

4. **Ingredient** – for storing ingredients, has the following fields:
* _Id_(bigint) is a field for identifying an entry in the table.
* _Name_(varchar(255)) – the name of the ingredient.
* _Calories_(int) - the number of calories in one hundred grams of the ingredient.
_* Amount_type_(varchar(64)) is the unit in which the amount of the ingredient will be measured, on the server side it is an enumeration type that includes GRAM, COUNT and SPOON.

5. **Dish_ingredient** – storage of ingredients included in the dish. Contains fields:
* _Id_ (bigint) is a field for identifying an entry in the table.
* _Dish_id_ (bigint) – reference to the dish for which the ingredient is stored.
* _Ingredient_id_ (bigint) – reference to the ingredient included in the dish.
* _Calories__ (int) - the calories that the ingredient in this dish has.
* _Amount_type_ (varchar(64)) is the unit in which the amount of the ingredient is measured, on the server side it is an enumeration type that includes GRAM, COUNT and SPOON.

6. **Customized_ingredient** – for storing user preferences in ingredients. Contains fields:
* _Id_ (bigint) is a field for identifying an entry in the table.
* _User_id_ (bigint) – reference to the user for whom the preference is saved.
* _Ingredient_type_ (bigint) – reference to the ingredient.
* _Type_ (varchar(64)) - type whether the user likes this ingredient or not, on the server side it is an enumeration type that contains LIKE and DISLIKE.

7. **Daily_dish** – to save a dish for one day. Contains fields:
* _Id_ (bigint) is a field for identifying an entry in the table.
* _Daily_menu_id_ (bigint) – a link to the DailyMenu in which this dish is included.
* _Dish_id_ (bigint) – reference to the dish
* _Type_ (varchar(64)) – type when the user needs to take a meal, on the server side it is an enumeration type that includes BREAKFEST, SUPPER, LUNCH and DINNER.

8. **Daily_menu** – storage of various dishes for one day. Contains fields:
* _Id_ (bigint) is a field for identifying an entry in the table.
* _Menu_id_ (bigint) – menu reference.
* _Date_ (date) – the date on which this menu was created.

9. **Dish_cathegory** – type of food, when it can be taken. Contains fields:
* _Id_ (bigint) is a field for identifying an entry in the table.
* _Name_ (varchar(64)) – the name of the category in uppercase with lowercase underscores.
* _Display_name_ (varchar(64)) – the name that will be displayed to the user.

10. **Dish_categories** – connection of a dish with its categories. Contains fields:
* _Dish_category_id_ (bigint) – reference to the category.
* _Dish_id_ (bigint) – reference to the dish.

# Entity relationship diagram

The Entiry Relationship diagram consists of ten collections. They have different relatationship.

There are relatationship **one to one** between **User** and **Menu**. 

There are relatationship **one to many** between **Menu** and **Daily_menu**.

There are relatationship **many to many** between:
* **Daily_menu** and **Dish**
* **Dish** and **Dish_category**
* **Dish** and **Ingredient**
* **User** and **Ingredient**
For relatationship many to many additional tables was created. They storing id both of entities. Some of them has extra information.

![image](https://user-images.githubusercontent.com/95054000/208769341-9793f7d0-38ab-4067-938f-5ad41461de92.png)
