**Objective**

ChewChew (name still a work-in-progress) is an app that will allow users to search for recipes that involve ingredients they currently have, rather than searching for recipes by keyword. In other words, by entering the names of ingredients the user already has available to them, they can find recipes for breakfast, lunch, or dinner options that use those ingredients.

**Audience**

The intended audience of my app includes anyone who prepares food for themselves and/or their family, but may or may not consider themselves to be skilled cooks. In addition, these users will most likely be looking to get the most out of everything they buy, since this app is intended to be used as a way of ensuring no foods the user buys gets wasted. Therefore, it may be fair to assume that my target audience would have enough disposable income to be able to provide for themselves, but perhaps not enough to afford being wasteful (low-to-middle class).

**Experience**

A typical user would start by noticing that he or she should probably go shopping for groceries soon, but they have several ingredients at home that have been sitting around for a while. To keep them from sitting too long and going bad, the user decides to open this app and enter the ingredients they have in order to see what can be made from them. After completing the list and hitting "Search", they find that a relatively simple meal can be made using most of the ingredients on the list they entered, along with a few others they don't have yet. This gives the user a much better idea of what to buy the next time they go grocery shopping, while simultaneously preventing the aforementioned foods from going bad from sitting for too long.
Similar apps include Handpick, which will be a very good example for me with its simple yet lovely UI.


**Technical**

- **External Services**: My app could definitely use some external services, perhaps a database of ingredients and what recipes they can be used to make. I will need some way of searching the Internet for recipes from a given list of ingredients. In addition, I will be using Realm to locally store the user's ingredients and prior searches.

- **Screens**: There would need to be at the very least 3 screens: one for viewing the list of of ingredients inputted by the user (and for clicking the search button once the list is complete), one for adding a new ingredient to the list, and one for displaying the list of recipes generated from the ingredients.

- **View/ViewControllers/Classes**: IngredientsTableViewController.swift, NewIngredientViewController.swift, RecipeTableViewController.swift, RecipeDisplayViewController.swift, IngredientTableViewCell.swift, IngredientDisplayViewController.swift, SearchHelper.swift?

- **Data Models**: Probably won't use Parse (unless if I need it for online searching with PFQuery?). Will need Realm to store all the information locally

**MVP Milestones**

Week 4:
- Data Models set up
- View Controller layout set up, basic flow established

Week 5: 
- IngredientsTableViewController fully functional (can enter ingredients and the list will be saved with Realm upon exiting the app) 
- Ingredient Display functionality implemented (get details on particular ingredient by selecting it on the table)
- Search function started, not necessarily finished
- Tutorial for users started

Week 6: 
- Search recipe from ingredient function mostly done, some finishing touches possibly required
- Can select recipe from search results to view more info
- Search history enabled, can allow users to look at previous searches
- User tutorial finished

Week 7:
- App fully functional, little to no errors found in testing, unpolished UI
- Tutorial implemented first time the user opens the app

Week 8:
- Polished UI, project complete