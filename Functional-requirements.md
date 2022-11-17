# Overview
This page contains all functional requirements of this project. These requirements describe how the system should work and behave, so they are very important and must be implemented in full.

## The User Functional Requirements

| #        | Functional Requirement Description                                                                                                                   |
| -------- | --------                                                                                                                                             |
| 1        | The unregistered user shall be able to see "Log In" and "Sign Up" buttons.                                                                           |
| 2        | The unregistered user shall register after filling in a registration form or log in using e-mail and password.                                       |
| 3        | The registration form shall have the following fields: "E-mail", "Password", "Full Name", "Age", "Gender", "Height", "Weight", "Exercise Frequency". |
| 4        | The registered user shall see the page with recommended weekly menu immediately after successful registration or login.                              |
| 5        | The registered user shall be able to see "View Menu", "Personal Cabinet" and "Sign Out" buttons.                                                     |
| 6        | The registered user shall be able to edit personal data and change password on the "Personal Cabinet" page.                                          |
| 7        | The registered user shall see the updated weekly menu after applying changes to their personal data.                                                 |
| 8        | The registered user shall see the page with information about the dish after selecting the dish from the weekly menu page.                           |
| 9        | The registered user shall see the list of favorite dishes after pressing "Favorite Dishes" button on the weekly menu page.                           |
| 10       | The registered user shall be able to select a dish as a favorite.                                                                                    |
| 11       | The registered user shall be able to remove a dish from the favorites list.                                                                          |
| 12       | The registered user shall be able to change a dish in the weekly menu.                                                                               |
| 13       | The registered user shall be able to select dishes which will form a shopping list after pressing "List of Ingredients" button.                      |
| 14       | The registered user shall see the shopping list after pressing "Form a Shopping List" button on the dishes selection page.                           |
| 15       | The registered user shall be able to add or remove ingredients from the shopping list.                                                               |
| 16       | The system shall update the shopping list page after the registered user applies changes to the shopping list.                                       |
| 17       | The registered user shall be signed out after pressing "Sign Out" button.                                                                            |

##  The Administrator Functional Requirements

| #        | Functional Requirement Description                                                                                                                                                     |
| -------- | --------                                                                                                                                                                               |
| 1        | The administrator shall be able to see "View Menu", "Add Ingredient", "Add Dish", "Edit Users", "Personal Cabinet", and "Sign Out" buttons.                                            |
| 2        | The administrator shall be able to perform same actions as the registered user: see the recommended weekly menu page, edit personal data on the "Personal Cabinet" page, log out etc.  |
| 3        | The administrator shall see a page with the "Create New Ingredient" form and ingredients list after pressing "Add Ingredient" button.                                                  |
| 4        | The "Create New Ingredient" form shall have two fields: "Ingredient Name" and "Caloric Value".                                                                                         |
| 5        | The system should update the page with the list of ingredients after the administrator fills the "Create New Ingredient" form and presses "Create New Ingredient" button.              |
| 6        | The administrator shall be able to remove an ingredient from the list of ingredients.                                                                                                  |
| 7        | The system shall update all dishes and all users' weekly menus dynamically after the administrator removes an ingredient.                                                              |
| 8        | The administrator shall be able to edit the ingredient's name and/or caloric value by selecting an ingredient from the list of ingredients and submitting changes to the form.         |
| 9        | The system shall update all users' weekly menus dynamically after the administrator applies changes to the ingredient's name and/or caloric value.                                     |
| 10       | The administrator shall see a page with the dishes list and "Create New Dish" form after pressing "Add Dish" button.                                                                   |
| 11       | The "Create New Dish" form shall contain four fields: "Dish Name", "Link To Image", "Name and Amount of Ingredient", "Category"; and two buttons: "Add Ingredient" and "Add Category". |
| 12       | The "Create New Dish" form should show an additional field named "Name and Amount of Ingredient" after the administrator presses "Add Ingredient" in the form.                         |
| 13       | The "Create New Dish" form should show an additional field named "Category" after the administrator presses "Add Category" in the form.                                                |
| 14       | The system should update the page with the list of dishes after the administrator fills the "Create New Dish" form and presses "Create New Dish" button.                               |
| 15       | The administrator shall be able to remove a dish from the list of dishes.                                                                                                              |
| 16       | The system shall update all users' weekly menus dynamically after the administrator removes a dish.                                                                                    |
| 17       | The administrator shall be able to edit the dish's name, image link, ingredients and/or categories by selecting a dish from the list of dishes and submitting changes to the form.     |
| 18       | The system shall update all users' weekly menus dynamically after the administrator applies changes to the dish's name, image link, ingredients and/or categories.                     |
| 19       | The administrator shall see a page with the list of existing users and two inactive buttons: "Assign Admin Rights" and "Remove Admin Rights" after pressing "Edit Users" button.       |
| 20       | The administrator shall be able to upgrade selected users from the list to administrators by pressing "Assign Admin Rights".                                                           |
| 21       | The administrator shall be able to downgrade selected users from the list to registered users by pressing "Remove Admin Rights".                                                       |
| 22       | The system shall update the access privileges of affected users after the administrator makes changes to the users list.                                                               |

