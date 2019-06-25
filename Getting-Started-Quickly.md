This tutorial assumes that you have your Brewery Pi on your network at IP address 69.69.69.69 and that you can access it by pointing a web browser at it's IP address. It also assumes that you are starting with fresh copy of Brewery Pi that has not yet been modified, otherwise the [Load the Getting Started Template](https://github.com/DeschutesBrewery/brewerypi/wiki/Getting-Started-Quickly/_edit#load-the-getting-started-template) section below could fail.

## Logging In

Point your browser to your Brewery Pi IP address. Click on "Log in" or the log in button ![Log In](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/login30x26.png). The default username and password is "pi" and "brewery", respectively.

## Load the Getting Started Template

Download (by right-clicking on and saving as) the [Getting Started Template](https://raw.githubusercontent.com/DeschutesBrewery/brewerypi/documentation/docs/templates/gettingStartedQuickly.sql) to your computer. The filename will be "gettingStartedQuickly.sql". Navigate to Raspberry Pi->Restore Database. Choose the Getting Started Template (gettingStartedQuickly.sql) that you just downloaded and click import ![Import](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/import30x26.png). If all goes well, you should receive a message stating "Database successfully restored.". At this point you'll have the Getting Started Quickly brewery configuration loaded on your Brewery Pi system and can continue with this tutorial.

## Configuring your Brewery

### Renaming your Enterprise

Navigate to Configuration->Brewery Modeling. Click edit ![Edit](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/edit30x26.png) on the My Company row. Change the Name and Abbreviation entries appropriately for your brewery. For example, "Deschutes Brewery" and "DB" respectively. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/save30x26.png).

### Renaming your Site

After renaming your enterprise, click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on it to drill down. Click edit ![Edit](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/edit30x26.png) on the My Site row. Change the Name and Abbreviation entries appropriately for your site. For example, at Deschutes Brewery, the main production site is called "Brew 2", so in this case, we'd use "Brew 2" and "B2" for the name and abbreviation, respectively. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/save30x26.png).

## Brand Management

### Add a New Brand

To add a new brand navigate to Configuration->Lookups. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the Brands row. Then click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/add30x26.png). Enter the Name of the brand, for example, Black Butte and click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/save30x26.png).

### Delete a Brand

To delete an existing brand navigate to Configuration->Lookups. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the Brands row. Then click delete ![Delete](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/delete30x26.png) on the brand row you want to delete.

## Elements

### What is an Element, you ask?

For the sake of this tutorial, you really just need to understand that elements are needed for [event frames](https://github.com/DeschutesBrewery/brewerypi/wiki/Getting-Started-Quickly#event-frames). What the f does that mean!? More to come on this subject, for now, just know that elements represent fermentors (FVs) and brite beer 
tanks (BBTs) at your brewery for this tutorial.

### Lets take a look at the FVs and BBTs at your Brewery

Navigate to Elements->Elements. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the FV row. You'll see the three (3) FVs for your brewery: FV01, FV02 and FV03. Now, using the breadcrumb navigation above the Elements header, click on your site.

![Elements Breadcrumb](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/Getting-Started-Quickly/elementsBreadcrumbNavigation.png)

Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the BBT row. You'll see the two (2) BBTs for your brewery: BBT01 and BBT02.

### Dude, that's not what we call our FVs and/or BBTs!?

No worries!

To edit a FV, navigate to Elements->Elements. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the FV row. Click edit ![Edit](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/edit30x26.png) on the FV you want to rename. Change the Name so that it adheres to your brewery conventions.

To edit a BBT, navigate to Elements->Elements. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the BBT row. Click edit ![Edit](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/edit30x26.png) on the BBT you want to rename. Change the Name so that it adheres to your brewery conventions.

### Dude, we have so many more FVs and/or BBTs!?

No worries!

To add a new FV, navigate to Elements->Elements. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the FV row. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/add30x26.png). Enter a Name for the FV and leave the Manage Tags checkbox checked.

To add a new BBT, navigate to Elements->Elements. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the BBT row. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/add30x26.png). Enter a Name for the BBT and leave the Manage Tags checkbox checked.

### Dude, we only have one FV and one BBT!?

No worries!

To delete a FV, navigate to Elements->Elements. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the FV row. Click delete ![Delete](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/delete30x26.png) on the FV you want to delete.

To delete a BBT, navigate to Elements->Elements. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the BBT row. Click delete ![Delete](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/delete30x26.png) on the BBT you want to delete.

## Event Frames

### What is an Event Frame, you ask?

In it's most simple form, an event frame is a start timestamp and end timestamp directly related to an event, process, or batch. Individual event frames will need an event frame template that has a specific name, and is tailored to a process such as a fermentation, beer storage, or a brew. Each event frame template can have multiple attribute templates, which allows timestamped values for the respective attribute to be entered for each active event frame. Using event frames will give batch like context to your time series data making it much easier to look up and analyze later.

### Starting a Fermentation Event Frame

To start a fermentation event frame navigate to Event Frames->Event Frames. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the FV row. Then click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the Fermentation row. Click the add button ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/add30x26.png) to start a new fermentation. Select the appropriate FV element from the dropdown. Click the save button ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/save30x26.png) to start the event frame.

### Add an Attribute to the Fermention Template

Navigate to Event Frames->Event Frames. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the FV row. Then click configure ![Configure](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/configure30x26.png) on the Fermentation row. Under Event Frame Attribute Templates click the add button ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/add30x26.png). Fill in the fields for the attribute you would like to record. Click the save button ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/save30x26.png) to add then new event frame template attribute.

### Enter Data for the Fermentation

From any screen navigate to Event Frames->Event Frames. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the FV row. Then click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the Fermentation row. Next click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the row with the Fermentation event frame you started earlier. Enter something like 69 in the value field for the Temperature attribute, then click the value field for Plato. Notice that the current timestamp is automatically entered for the temperature value. Enter 6.9 in the Plato field and click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/save30x26.png).

### Starting a Brite Beer Storage Event Frame

Navigate to Event Frames->Event Frames. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the BBT row. Next click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/select30x26.png) on the Brite Beer Storage row. Note that this is similar to starting a Fermentation event frame, but it's a different event frame template. Click the add button ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/add30x26.png). Select the appropriate BBT from the drop down, and change the Name field to something that is understood at your brewery. Click the save button ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/documentation/docs/images/glyphs/save30x26.png) to start the Brite Beer Storage event frame.
