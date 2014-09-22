How to update the statistics

1. Navigate to \RCOPublicLands\scripts\appServer\src\data in the console.
2. Find the generatejson.js file in this folder. 
3. If you have new csv files, add them to this folder.
4. Open the generatejson.js file
5. Update the "targetData" json variable with your new csv targets for each type. There will be a csvTarget variable for each type (Congressional, Counties, Legistlative, Wrias, Statewide).
6. Run the following commands to update each json file:
    node generatejson.js counties
    node generatejson.js congressional
    node generatejson.js legislative
    node generatejson.js wrias
    node generatejson.js statewide

If you have any problems running these commands, check your csv files to make sure they are delimited with commas and that their structure matches the previous csv files that are in this folder. The statewide csv should have 3 columns in the order of Acres, Acquisition Cost, and Agency. The other types will have an order of Acres, Acquisition Cost, Name, and Agency. The code also assumes that first line has headers, so if your files do not, update line 84 in generatejson.js to "if(count > -1)".