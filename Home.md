### Purpose
To install new and old switches with an interactive and standardized process.
The script should automatically handle all normal circumstances and solve peculiarities that otherwise have to be handled separately, as well as reduce personal dependencies on specific tasks.
Simplify by grouping together common functions.
Remove uncertainty by eliminating error messages that normally occur with features that are not supported on all models.

### The script
The script is written in Python to be used with SecureCRT.

The script is developed with the goal…  
- ...that the script can be freely distributed outside the municipality, via for example Github (Only with selected parts)  
- ...that no settings or configuration specific to Kungsbacka are exposed in the script (Fully fulfilled)  
- ...that it should work with Windows, but be able to scale to other OSes in the long term (fully fulfilled)  
- ...that current "best-practice" regarding coding in Python must be followed (hopefully so...)  
- ...that the documentation must be clear and descriptive for others who might read the code  
- ...that the use of global variables must be kept to a minimum  
- ...that all functions should stand for it self to be used else where  
- ...avoid Pythonic code as it makes the code harder to read

The script uses the API to integrate with various support systems.
Verification of files and input of data via the dialogs takes place, as well as verification of the physical properties of the respective switch model.  
There is an integration via SecureCRT so some functions in the script are unique for this, the script will not work without this application.  
JSON files are used for settings and information about networks and supported switch models. This is to create a dynamic in which changes can take place without the source code having to change.  
Information is retrieved from the property register in the form of an export to Excel.  

The script can be found in Network's Team files under the Scripts directory. When the script is executed via SecureCRT a menu will appear. You always return to this menu when an option has been completed.  

Modules used by Python are updated once a month. The reason for this is that it takes a while, and I want to avoid that every time the script runs.
The missing modules are installed by the script, as well as downloading the locally stored key file if necessary.  

All credentials and keys are obtained from Passbolt through its API. This means that nothing sensitive is stored on any disk.  

### Execution
The script is run from SecureCRT in its Script menu, and then you use the menu. In the menu you enter the option you are interested in. 
The script can also be run from the "Button Bar" and directly start a option by enterering the option as a "Arguments".  

### Documentation
In the code there are references for regex to regexr.com with examples. Other documentation can be found in the code.  
The code is verified with Pylint and gives 10 out of 10 points, and is verified with Mypy without remark.