Great question! Let’s talk a little bit more about Tags and Elements in Brewery Pi. Any data your want to record in Brewery Pi is captured using what’s called a Tag. A Tag can capture nominal (i.e. Brand Name, Pass/Fail, Yes/No, etc.) or continuous (i.e. Temperature, Plato, pH, etc.) data. An Element is simply a grouping of Tags. This can be a physical grouping like a fermenting vessel (FV) that has a brand, temperature, gravity, pH, etc. However, an Element can also be something more abstract, like a gravity board for all your FVs, that groups Plato and temperature Tags for all of your FVs.

Let’s create an Element for entering Plato and temperature data for all FVs from the [Getting Started Quickly](https://github.com/DeschutesBrewery/brewerypi/wiki/Getting-Started-Quickly) tutorial that has FV01, FV02 and FV03.

1. Navigate to Elements->Elements.
2. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png).
3. Enter “Gravity Board” for the Element Template Name.
4. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png) to create the new Element Template.
5. Click configure ![Configure](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/configure30x26.png) on the “Gravity Board” row.
6. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png) to add a new Element Attribute Template to the "Gravity Board" Element Template.
7. Enter “FV01 Plato” for the Name and “°P” for the Unit.
8. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png) to create the new Element Attribute Template for “FV01 Plato”.
9. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png) to add a new Element Attribute Template to the Gravity Board.
10. Enter “FV01 Temperature” for the Name and “°F” for the Unit.
11. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png) to create the new Element Attribute Template for "FV01 Temperature".
12. Repeat steps 6 through 11 for FV02 and FV03.
13. Navigate to Elements->Elements.
14. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the “Gravity Board” row.
15. Click add ![Add](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/add30x26.png).
16. Enter “FV Gravity Checks” for the Element Name.
17. Uncheck “Manage Tags”.
18. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png) to create the new “FV Gravity Checks” Element.
19. Click configure ![Configure](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/configure30x26.png) on the “FV Gravity Checks” row.
20. Next associate each Element Attribute with the appropriate Tag. For example, Element Attribute Template “FV01 Plato” should be associated with Tag “MC_MS_C_FV01_Plato”, “FV01 Temperature” should be associated with Tag “MC_MS_C_FV01_Temperature” and so on and so forth for FV02 and FV03. Note that “MC” will be the target Enterprise Abbreviation, “MS” will be the target Site Abbreviation and “C” will be the target Area Abbreviation of the appropriate tag for your Brewery Pi system.
21. Click save ![Save](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/save30x26.png) save the Element Attribute Tag associations for “FV Gravity Checks”.
22. Navigate to Elements->Elements.
23. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the “Gravity Board” Element Template row.
24. Click select ![Select](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/glyphs/select30x26.png) on the “FV Gravity Checks” Element row.

At this point you have a user interface to enter and visualize Plato and temperature data for all your FVs on one screen.
