This tutorial assumes that:

1. You have your Brewery Pi connected to your network. See [What do I need to run Brewery Pi?](https://github.com/DeschutesBrewery/brewerypi/wiki/Frequently-Asked-Questions#what-do-i-need-to-run-brewery-pi) for a list of hardware. You can find Brewery Pi images for major and minor (X.0.0 and X.Y.0) releases [here](https://github.com/DeschutesBrewery/brewerypi/releases). The image file will be called brewerypi-vX.Y.0.zip where 'X' and 'Y' are the major and minor version numbers, respectively. Download, unzip and write this image to your Raspberry Pi Micro SD card.
2. You know the IP address of your Brewery Pi.
3. You can access your Brewery Pi by pointing a web browser at it's IP address.

It also assumes that you are starting with fresh copy of Brewery Pi that has not yet been modified, otherwise the [Load the Getting Started Template](https://github.com/DeschutesBrewery/brewerypi/wiki/Getting-Started-Quickly#load-the-getting-started-template) section below could fail.

# Logging In

1. Point your browser to your Brewery Pi IP address. See [Your connection is not private, This site is not secure, etc. browser warnings when trying to access Brewery Pi](https://github.com/DeschutesBrewery/brewerypi/wiki/Frequently-Asked-Questions#your-connection-is-not-private-this-site-is-not-secure-etc-browser-warnings-when-trying-to-access-brewery-pi) if presented with a terrifying warning message.
2. Click log in ![Log In](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/login30x26.png).
3. Use the default username and password which are "pi" and "brewery", respectively.
4. Click log in ![Log In](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/login30x26.png).

# Load the Getting Started Template

1. Download (by right-clicking on and saving as) the [Getting Started Template](https://raw.githubusercontent.com/DeschutesBrewery/brewerypi/master/db/templates/gettingStartedQuickly.sql) to your computer. The filename will be "gettingStartedQuickly.sql".
2. Navigate to Raspberry Pi->Restore Database.
3. Choose the Getting Started Template (gettingStartedQuickly.sql) that you just downloaded and click import ![Import](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/import30x26.png).

If all goes well, you should receive a message stating "Database successfully restored.". At this point you'll have the Getting Started Quickly brewery configuration loaded on your Brewery Pi system and can continue with this tutorial.

# Configuring your Brewery

## Renaming your Enterprise

1. Navigate to Configuration->Brewery Modeling.
2. Click edit ![Edit](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/edit30x26.png) on the My Company row.
3. Change the Name and Abbreviation entries appropriately for your brewery. For example, "Deschutes Brewery" and "DB" respectively.
4. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).

## Renaming your Site

1. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on your enterprise you just renamed above.
2. Click edit ![Edit](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/edit30x26.png) on the My Site row.
3. Change the Name and Abbreviation entries appropriately for your site. For example, at Deschutes Brewery, the main production site is called "Brew 2", so in this case, we'd use "Brew 2" and "B2" for the name and abbreviation, respectively.
4. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).

# Brand Management

## Add a New Brand

1. Navigate to Configuration->Lookups.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Brands row.
3. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png).
4. Enter the Name of the brand, for example, Black Butte.
5. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).

## Delete a Brand

1. Navigate to Configuration->Lookups.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Brands row.
3. Click delete ![Delete](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/delete30x26.png) on the brand row you want to delete.

# Elements (FVs and BBTs)

## What is an Element, you ask?

For the sake of this tutorial, you really just need to understand that elements are needed for [event frames](https://github.com/DeschutesBrewery/brewerypi/wiki/Getting-Started-Quickly#event-frames-fermentations-and-brite-beer-storage). What the f does that mean!? More to come on this subject, for now, just know that elements represent fermenting vessels (FVs) and brite beer tanks (BBTs) at your brewery.

## Lets take a look at the FVs and BBTs at your Brewery

1. Navigate to Elements->Elements.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row. 

You'll see the three (3) FVs for your brewery: FV01, FV02 and FV03.

3. Now, using the breadcrumb navigation above the Elements header, click on your site.

![Elements Breadcrumb](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/gettingStartedQuickly/elementsBreadcrumbNavigation.png)

4. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row. 

You'll see the two (2) BBTs for your brewery: BBT01 and BBT02.

## That's not what we call our FVs and/or BBTs. How do I rename them?

To edit a FV:

1. Navigate to Elements->Elements.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row.
3. Click edit ![Edit](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/edit30x26.png) on the FV you want to rename.
4. Change the Name so that it adheres to your brewery conventions.

To edit a BBT:

1. Navigate to Elements->Elements.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row.
3. Click edit ![Edit](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/edit30x26.png) on the BBT you want to rename.
4. Change the Name so that it adheres to your brewery conventions.

## We have so many more FVs and/or BBTs. How do I add more?

To add a new FV:

1. Navigate to Elements->Elements.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row.
3. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png).
4. Enter a Name for the FV and leave the Manage Tags checkbox checked.
5. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png) to create the new FV.

To add a new BBT:

1. Navigate to Elements->Elements.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row.
3. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png).
4. Enter a Name for the BBT and leave the Manage Tags checkbox checked.
5. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png) to create the new BBT.

### We only have one FV and one BBT. How do I delete them?

To delete a FV:

1. Navigate to Elements->Elements.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row.
3. Click delete ![Delete](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/delete30x26.png) on the FV you want to delete.

To delete a BBT:

1. Navigate to Elements->Elements.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row.
3. Click delete ![Delete](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/delete30x26.png) on the BBT you want to delete.

# Event Frames (Fermentations and Brite Beer Storage)

## What is an Event Frame, you ask?

For the sake of this tutorial, you really just need to understand that event frames represent fermentations taking place in FVs and bright beer storage taking place in BBTs.

## Starting a new Fermentation

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Fermentation row.
4. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png) to start a new fermentation.
5. Select the appropriate FV Element from the dropdown that the fermentation will take place in.
6. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png) to start the fermentation.

## Enter Fermentation Data

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Fermentation row.
4. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the row with the Fermentation you you want to enter data on.
5. Enter a value, like 69 for example, for the Temperature.
6. Enter a value, like 12.5, for the Plato.
7. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).

## We collect pH on Fermentations. How do I add this?

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row.
3. Click configure ![Configure](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/configure30x26.png) on the Fermentation row.
4. Under Event Frames Attribute Templates click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png).
5. Fill in pH for the Name and select pH for the Unit.
6. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).
7. [Enter Fermentation Data](https://github.com/DeschutesBrewery/brewerypi/wiki/Getting-Started-Quickly#enter-fermentation-data) and you'll see a field for entering pH data.

## Ending a Fermentation

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Fermentation row.
4. Click stop ![Stop](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/stop30x26.png) on the row of the Fermentation you you want to end.

## That Fermentation I just ended is no longer visible. How do I find it?

By default only active fermentations are shown so that your list of fermentations is not overwhelming.

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Fermentation row.
4. Click "1 Mo", "2 Mo", "3 Mo", "6 Mo", "9 Mo", "1 Yr", or "All" to the right of the Event Frames header to show fermentations for the desired time range, as illustrated below.

![Event Frames Desired Time Range](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/gettingStartedQuickly/eventFramesDesiredTimeRange.png)

## Starting a new Brite Beer Storage

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Brite Beer Storage row.
4. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png) to start a new brite beer storage.
5. Select the appropriate BBT Element from the dropdown that the brite beer storage will take place in.
6. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png) to start the brite beer storage.

## Enter Brite Beer Storage Data

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Brite Beer Storage row.
4. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the row with the Brite Beer Storage you you want to enter data on.
5. Enter a value, like 2.2, for the CO2.
6. Enter a value, like 32 for example, for the Temperature.
7. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).

## We collect sensory pass/fail on BBTs. How do I add this?

Since we are looking to collect nominal data (Pass, Fail) vs. continuous data (6.9, 32, 0) we'll need to add a Lookup to record pass/fail on BBTs for sensory. See [What is a Lookup and why would I use it?](https://github.com/DeschutesBrewery/brewerypi/wiki/Frequently-Asked-Questions#what-is-a-lookup-and-why-would-i-use-it) for an explanation of lookups in Brewery Pi.

1. Navigate to Configuration->Lookups.
2. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png) to add a new lookup.
3. Enter "Pass/Fail" for the Name.
4. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).
5. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Pass/Fail row.
6. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png) to add a new value for the Pass/Fail lookup.
7. Enter "Pass" for the Name.
8. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).
9. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png) to add a new value for the Pass/Fail lookup.
10. Enter "Fail" for the Name.
11. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).

Now let's add a field to record sensory pass/fail data.

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row.
3. Click configure ![Configure](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/configure30x26.png) on the Brite Beer Storage row.
4. Under Event Frames Attribute Templates click add lookup ![Add Lookup](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/addLookup68x26.png).
5. Fill in Sensory for the Name and select Pass/Fail for the Lookup.
6. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png).
7. [Enter Brite Beer Storage Data](https://github.com/DeschutesBrewery/brewerypi/wiki/Getting-Started-Quickly#enter-brite-beer-storage-data) and you'll see a field for entering sensory pass/fail data.

## Ending a Brite Beer Storage

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Brite Beer Storage row.
4. Click stop ![Stop](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/stop30x26.png) on the row of the Brite Beer Storage you you want to end.

## That Brite Beer Storage I just ended is no longer visible. How do I find it?

By default only active brite beer storages are shown so that your list of brite beer storages is not overwhelming.

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Brite Beer Storage row.
4. Click "1 Mo", "2 Mo", "3 Mo", "6 Mo", "9 Mo", "1 Yr", or "All" to the right of the Event Frames header to show brite beer storages for the desired time range, as illustrated below.

![Event Frames Desired Time Range](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/gettingStartedQuickly/eventFramesDesiredTimeRange.png)

# How do I view all the data I've been collecting?

Now that you're able to track fermentations and brite beer storage, let's look at some of the builtin in ways of visualizing data in Brewery Pi using [Grafana](https://grafana.com/).

## Digital White Board of Active Fermentations and Brite Beer Storage

1. Navigate to Event Frames->Event Frames.
2. Click graph ![Graph](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/graph30x26.png) below the Event Frames Element Templates header.
3. The default username and password is "pi" and "brewery", respectively.

This dashboard shows all of your active Fermentations and Brite Beer Storage.

### I only want to see my Fermentations or Brite Beer Storage.

1. Click the drop down next to Event Frame Templates.
2. Select Fermentation or Brite Beer Storage to filter out the other.

### I only want to see some attributes not all of them.

1. Click the drop down next to Event Frame Attribute Templates.
2. Select the attributes you want to filter out the ones you don't want to see.

## Graphing a Fermentation

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the FV row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Fermentation row.
4. Click graph ![Graph](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/graph30x26.png) on the row of the Fermentation you want to graph.

### I only want to graph some attributes not all of them.

1. Click the drop down next to Attributes.
2. Select the attributes you want to filter out the ones you don't want to see.

## Graphing a Brite Beer Storage

1. Navigate to Event Frames->Event Frames.
2. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the BBT row.
3. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the Brite Beer Storage row.
4. Click graph ![Graph](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/graph30x26.png) on the row of the Brite Beer Storage you want to graph.

### I only want to graph some attributes not all of them.

1. Click the drop down next to Attributes.
2. Select the attributes you want to filter out the ones you don't want to see.
