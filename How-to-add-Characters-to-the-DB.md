# First Steps

Pretty much everything will be done in common/data

The first thing to check is units.js

in here we will find the list of Units listed by their ID, the ID of a row is the Number of that row minus 1.
So Base Buggy is on line 39 but his ID is 38.

If for some Reason we are missing Data on a few whole Units, you need to add Empty [] as a placehodler for them.

## Basic Info
Now to the Unit Info themselfes:
Example:

	[ "Monkey D. Luffy", "STR", "Fighter", 2, 1, 5, 0, 5, 163, 42, 15, 8, 134, 68, 15, 1 ]

is According to the form

	["Name","Type","Class",Stars,Cost,Combo,Slots,Max Level,EXP to Max, Min HP, Min ATK, Min RCV, Max HP, Max ATK, Max RCV,Complete Info?]

if the Unit has two Types add them like this: ["Type1","Type2"]

if Complete info is set to 0, it will show up in the Data Gathering Tap, If it is 1 it won't

## Captain/Special Description

The Name/Detail of both the Captain Ability and the Special is saved in details.js

You will have to add them like this:

	ID: {
		captain: "Captain Ability Description",
		specialName: "Special Ability Name",
		special: "Special Ability Description",
		specialNotes: "Additional Notes for the Special"
	},

