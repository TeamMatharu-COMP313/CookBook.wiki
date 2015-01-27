    
### User Story pattern:
***
>1.User Story - 
>>a. Iteration -   
>>b. Description -   
>>c. Tasks -   
>>d. Acceptance Test -   
>>e. Estimation -   

## App name - Cook-Book                                       
## 2015-01-26

### User Story 1 – Main Page

>>**User Story:** User should be able to start app with Cookbook page.

>>**Description:** In main page user should see 4 buttons like Courses, Meals, Main Ingredients and Occasions and Cooking Style. User should also see a logo. when user click any of the above then user should be pointed to the respective activity.

>>**Task :-**
>>> Designing UI- 0.5 Point

>>> Add 4 buttons and Redirecting to next activity-1.0 Point

>>> Open a confirmation dialog(Are you sure you want to quit app?) when user hits back button from main page.-1.0 Point

>>**Related/Depend/Blocked:** N/A

>>**Test:** User should be able to see 4 buttons like Courses, Meals, Main Ingredients and Occasions and Cooking Style. When user clicks to any button then should point to respective screen.

>>**Estimate:** 2.5 Point

### User Story 2 – Sub Meal Page

>>**User Story:** User should be able to see list of all sub meals under their main meals

>>**Description:** Like Appetizers and Snacks in Courses, Breakfast and Brunch in Meals etc.

>>**Task :-**

>>> Designing UI - 0.5 point

>>>Course - User hits courses from main landing page then user should see a new activity with appropriate sub courses- 1.0 Point

>>>Meals- User hits meals from main landing page then user should see a new activity with appropriate sub meals- 1.0 Point

>>> Main Ingredients- User hits main ingredients button from main landing page then user should see a new activity with appropriate sub main ingredients- 1.0 Point

>>> Occasion and cooking styles- User hits occasion and cooking style button from main landing page then user should see a new activity with appropriate sub cooking style.- 1.0 Point

>>> Providing Data for the button text- 0.5 Point

>>**Related/Depend/Blocked:** Depends on User Story 1

>>**Test:** User should be able to see all buttons of Courses and when user clicks to any button then should point to respective screen.

>>**Estimate** - 5 points

### User Story 3 – Sub meal Page

>>**User Story:** User should be able to select sub-recipes under sub menu.

>>**Description:** When user hits “Appetizers and Snacks” button then user should see lists of all Appetizers and Snacks By Recipe.

>>**Task :-**

>>> Designing UI- 0.5 Point

>>> (From Courses sub menu) - User hits sub meal from main sub meal page then user should able to see sub recipes populated in a new activity with appropriate sub recipes-1.5 Point

>>> (From Meals sub menu) - User hits sub meal from main sub meal page then user should able to see sub meals populated in a new activity with appropriate sub meals-1.5Point

>>> (From Main Ingredients sub menu) - User hits sub meal from main sub meal page then user should able to see sub meals populated in a new activity with appropriate sub main ingredients-1.5Point

>>> (From Occasion and cooking style sub menu) - User hits sub meal from main sub meal page then user should able to see sub meals populated in a new activity with appropriate sub occasion and cooking style-1.5Point

>>> Providing Data for the button text- 0.5 Point

>>**Related/Depend/Blocked:** Depends on User Story 2

>>**Test:** User should be able to see list of all Snacks like crackers, pasta, pastry, dips, and snacks for kids and when user clicks to any button then should point to respective screen.

>>**Estimate** - 7 points

### User Story 4– Recipe Page(Spinner)

>>**User Story:** User should be able to select the sub-menu and should be opened with main recipe page with spinner.

>>**Description:** User should see Spinner, When user hits “One of Appetizers and Snacks” button then user should see pictures of that recipes, ingredients, directions, and videos.

>>**Task :-**
>>> Creating UI -  1 point

>>> User should be able to see the spinner with recipes name - 1.5 points

>>>**Note :** User should see the selected name in case there is nothing selected.

>>> Providing Data for the button text- 0.5 Point

>>> User hits recipe from spinner then user should see a new activity with appropriate recipe- 1.0 Point

>>> Add Courses button and redirecting to app courses page

>>**Related/Depend/Blocked:** Depends on User Story 3

>>**Test:** User should be able to see only one selected item of snacks with details.

>>**Estimate:** 4 Point

### User Story 5– Recipes Details for Courses menu

>>**User Story:** User should be able to see the swipe tab for all recipes of Courses

>>**Description:** When user hits recipe from spinner then user should see a swipe tab which will show the details for introduction of recipe, ingredients, directions, and videos.
 
>>**Task :-**

>>> Designing UI- 1.0 Point

>>> Providing Data for the button text- 1.0 Point

>>> User should be able to see recipe details for Appetizers and Snacks- 1.5 Point

>>> User should be able to see recipe details for Bread Recipes- 1.5 Point

>>> User should be able to see recipe details for Desserts- 1.5 Point

>>> User should be able to see recipe details for Drinks- 1.5 Point

>>> User should be able to see recipe details for Main Dishes- 1.5 Point

>>> User should be able to see recipe details for Salad Recipes- 1.5 Point

>>> User should be able to see recipe details for Side Dishes- 1.5 Point

>>> User should be able to see recipe details for Soups, Stews and Chili- 1.5 Point

>>> Sync Data with Cloud server and provide URLs - 1.5 Point

>>**Related/Depend/Blocked:** Depends on User Story 2

>>**Test:** User should be able to see swipe tab for all the recipes of course menu and  when user clicks to any button then should point to respective screen.

>>**Estimate:** 15.5 Point

### User Story 6– Recipes Details for Meals menu

>>**User Story:** User should be able to see the swipe tab for all recipes of Meals menu

>>**Description:** When user hits recipe from spinner then user should see a swipe tab which will show the details for introduction of recipe, ingredients, directions, and videos. 

>>**Task :-**

>>> Designing UI- 1.0 Point

>>> Providing Data for the button text- 1.0 Point

>>> User should be able to see recipe details for Breakfast and Brunch - 1.5 point

>>> User should be able to see recipe details for Lunch Recipes- 1.5 Point

>>> User should be able to see recipe details for Dinner Recipes- 1.5 Point

>>> Sync Data with Cloud server and provide URLs - 1.5 Point

>>**Related/Depend/Blocked:** Depends on User Story 2

>>**Test:** User should be able to see swipe tab for all the recipes of Meals menu and  when user clicks to any button then should point to respective screen.

>>**Estimate:** 8.0 Points

### User Story 7– Recipes Details for Main Ingredients menu

>>**User Story:** User should be able to see the swipe tab for all recipes of Main Ingredients menu

>>**Description:** When user hits recipe from spinner then user should see a swipe tab which will show the details for introduction of recipe, ingredients, directions, and videos. 

>>**Task :-**

>>>Designing UI- 1.0 Point

>>> Providing Data for the button text- 1.0 Point

>>> User should be able to see recipe details for Fruits and Vegetables - 1.5 point

>>> User should be able to see recipe details for Meat and Poultry- 1.5 Point

>>> User should be able to see recipe details for Pasta and Noodles- 1.5 Point

>>> User should be able to see recipe details for Seafood Recipes- 1.5 Point

>>> Sync Data with Cloud server and provide URLs - 1.5 Point

>>**Related/Depend/Blocked:** Depends on User Story 2

>>**Test:** User should be able to see swipe tab for all the recipes of Main Ingredients menu and  when user clicks to any button then should point to respective screen.

>>**Estimate:** 9.5 Point

### User Story 8– Recipes Details for Occasions and Cooking Style menu

>>**User Story:** User should be able to see the swipe tab for all recipes of Occasions and cooking styles.

>>**Description:** When user hits recipe from spinner then user should see a swipe tab which will show the details for introduction of recipe, ingredients, directions, and videos. 

>>**Task :-**

>>> Designing UI- 1.0 Point

>>> Providing Data for the button text- 1.0 Point

>>> User should be able to see recipe details for BBQ & Grilling - 1.5 point

>>> User should be able to see recipe details for Everyday Cooking- 1.5 Point

>>> User should be able to see recipe details for Healthy Recipes- 1.5 Point

>>> User should be able to see recipe details for Holidays and Events- 1.5 Point

>>> User should be able to see recipe details for Ingredients- 1.5 Point

>>> User should be able to see recipe details for U.S. Recipes- 1.5 Point

>>> User should be able to see recipe details for World Cuisine- 1.5 Point

>>> Sync Data with Cloud server and provide URLs - 1.5 Point

>>**Related/Depend/Blocked:** Depends on User Story 2

>>**Test:** User should be able to see swipe tab for all the recipes of Occasion and cooking style menu and when user clicks to any button then should point to respective screen.

>>**Estimate:** 14 Point


