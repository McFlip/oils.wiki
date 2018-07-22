# How this guide is organized
Each object in the app has its own page listing properties and methods. See below for an explanation.

## Objects
This app allows you to work with the **objects** listed below. An object is simply a digital representation of a real-world object. Objects can be related to each other in **is-a** or **has-a** relationships.  For example, an oil is a type of inventory item, and a recipe has oils or other objects in its ingredients list. You must be mindful of these relationships when creating objects. For example, you can't add an oil to a recipe if that oil doesn't exist yet in the app.

* Inventory Items
* Inventory Item Sub-categories (oils, kits, diffusers, etc.)
* Uses
* Recipies 

## Properties & Methods
Objects have **properties** and **methods**. A property is simply an attribute that you keep track of for an object, such as the quantity of an inventory item. A method is something that you do with an object. This guide will follow the CRUD acronym which stands for

* Create
* Read
* Update
* Delete

# Site Pages
The app is organized into 5 different pages or views. 

* Home
* Inventory
* Search
* Product Details
* Use Details

The main purpose of the home page is to display the README from the GitHub repository so that you know when to update your app. The inventory page is where you manage your inventory and the search page allows you to search for products and recipes by use case. You can reach one of the detail pages from the inventory or search page.