This tutorial is using the [Getting Started Template](https://raw.githubusercontent.com/DeschutesBrewery/brewerypi/master/db/templates/gettingStartedQuickly.sql) as it's environment.

You'll need to be logged in as a user that belongs to the "Administrator" role, like the default "pi" user.

# Creating an Event Frame Template View

1. Navigate to the configuration page of the Event Frame Template that you want to create view for. In this example, we'll create a view for the "Fermentation" Event Frame Template.

2. Scroll down to the bottom of the configuration page a click the button to add a new Event Frame Template View.

3. Give it a name and, optionally, a description.

4. Check the "Default" box if you want this view to be the default view that is shown for this Event Frame Template for data entry and reporting. You can only have one default view per Event Frame Template and if no view is marked as default, all attributes will be we shown as default.

5. Check the "Selectable" box if you want this view to be available to users.

In this example we'll create 2 views - one named "Gravities" and mark it as the default and one named "Status".

# Configuring an Event Frame Template View

After you save the view you're presented with a screen to configure it. Here you can customize two things:

1. What options will be displayed. Do you want to show the Event Frame Name, Element Name or both (one must be selected)? You might also not want to display all the buttons and timestamps for a specific view. This is helpful in making your screen smaller for mobile devices. 

2. What Event Frame Attribute Templates to display and in what order. Click the "Include?" box to include an Event Frame Attribute Template in the view. Click and hold the "Order" number to change the order in which the Event Frame Attribute Templates will be displayed.

When you are finished configuring the view, click save.

For our two examples, the "Gravities" view is just going to display the "Element Name" and none of the buttons. The only Event Frame Attribute Templates that will be displayed are "Temperature" and "Plato" in this order. 

The "Status" view is going to display the "Event Frame Name" and all of the buttons. The only Event Frame Attribute Templates that will be displayed are "Brand" and "State" in this order.

# Using an Event Frame Template View

The views you create for Event Frame Templates will now be accessible for data entry and reporting as shown below:


