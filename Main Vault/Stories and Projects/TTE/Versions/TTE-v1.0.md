### **ID MANAGEMENT DEMO**
- Create serializable test class
- Create amount class
- Save / Load test one test class

Files are ordered into sections using the enum
For example, if you input the enum "ITEM" which is equal to 1, it'll save in section 1
Each line contains a different piece of data in JSON format

- ID Manager
	- IDs
		- They're a unique number assigned to each new piece of content
		- More unique than names
	- Has Dependencies (ID)
		- Use ID type system to get lists of applicable content
		- Check if the ID is referenced anywhere, if so, 
		- Check if the item's ID is referenced anywhere
		- Return true if it is and run an error message that shows where
		- Return false if it isn't
	- Request ID
		- Null Objects have ID = 0, so never return 0
		- It should pull up the list of content IDs, and find the earliest available ID for a new piece of content
			- If no ID = 0 exists, create null object
		- Run validate ID on new ID
		- Return New ID
	- Request Data (type, ID)
		- Returns Decompiled JSON
		- if ID = 0, return null

### **DATA SCRIPT**
Design Philosophy
- Don't cause problems down the line
- Verify everything
- Make it easily expandable

To Do
- Create classes for all datatypes
	- Getters and Setters for all data
		- Input validation
	- Make class serializable for JSON
	- Add default values


### **SAVE MANAGER SCRIPT**
Design Philosophy
- Easily understood error messages
- Extensive validation and reference checking
- Clean, efficient, expandable
- JSON
- Store data with an auto incrementing ID for references instead of by name
- Disallow item features that grant the current item

Preferences File
- Create File
- Destroy File
- Edit File
	- Username
	- SFX Volume
	- Music Volume

Library File
- Create File
	- Create Null objects at ID = 0
- Destroy File
- Import File
- Export File
- Edit File
	- Name
	- Description
	- Level
- Validate Data
- Add Data
- Remove Data
	- References checker to prevent missing dependencies error
- Get Data
- Get All Data of Type
- Get All Data of Type as List of Strings
- Edit Data

Character File
- Create File
- Destroy File
- Import File
- Export File
- Get Character Data
- Overwrite Character Data

### **CONSOLE MANAGER SCRIPT**
Design Philosophy
- Incorporate balancing suggestions where possible
- Validate all input
- Clean, efficient, expandable

Commands
- Input Validation
	- Strings
	- Integers
	- Floats
	- Bools
	- Lists
	- Selection from list
- Input Interpretation
	- Request Data of Type
	- Type is broken into each of its parts
	- Each part is requested from the user
	- If a part is a list, use list requesting
- Commands
	- Balancing
	- Item Rarity Interpreter