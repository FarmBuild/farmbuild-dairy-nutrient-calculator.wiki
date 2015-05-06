**Summary:** Using FarmBuild Nutrient Calculator to calculate nutrient exported from the farm in culled cows

**Environment:** QA Test environment, Existing calculator environment

**Description:** The user is able to calculate cows purchased nutrient summaries using the 'Farm Build Nutrient Calculator' by providing an array of cows.

**Pre-Condition:**

Cow type data available

Cow weight data available

**Steps to Complete:**

_**Step 1-**_ 

1. Select "Heavy adult cattle" type from Type dropdown, enter 2 for Number of Cows

2. Select "Average adult cattle" type from Type dropdown, enter 1 for Number of Cows

3. Hit "Add Cow" button and then "Calculate nutrient" button


_**Expected Result:**_ 

1- Cows Table should be updated with a new record that shows added cows

* Type: Heavy adult cattle
* Number of Cows: 2
* Average weight (kg): 350
* Total weight (kg): 1300

2- Cows Table should be updated with a new record that shows added cows

* Type: Average adult cattle
* Number of Cows: 1
* Average weight (kg): 500
* Total weight (kg): 500

3- Summary should be updated with nutrient values

* Number of Cows: 3
* Total weight (Kg): 1800,
* Phosphorus (Kg): 12.96,
* Potassium (Kg): 3.60,
* Sulphur (Kg): 14.40,
* Nitrogen (Kg): 50.40


_**Step 2-**_ 

1. Add new cow type, providing name = newType and Weight = 100 
2. Hit "Add Type" button.

_**Expected Result:**_ 

Table should be updated with new type

1. Name: newType
2. Weight: 100
3. As the last record in table


_**Step 3-**_ 

1. Add new cow type and Using new cow type for calculating nutrient
2. Enters name = newTest2 and Weight = 100 
3. Hit "Add Type" button.
4. Select the new "newTest2" type from Type dropdown, 
5. Enter 1 for Number of Cows 
6. Hit "Add Cow" button
7. Hit "Calculate nutrient" button.

_**Expected Result:**_ 

1 - Table should be updated with new type:

* name: newTest2
* weight: 100

2 - As the last record in table and cows table should be updated with a new record that shows added cows

* Type: newType2
* Number of Cows: 1
* Average weight (kg): 100
* Total weight (kg): 100

3 - Summary updated with nutrient values

* Number of Cows: 4
* Total weight (Kg): 1900
* Phosphorus (Kg): 13.68
* Potassium (Kg): 3.8
* Sulphur (Kg): 15.20
* Nitrogen (Kg): 53.20

_**Step 4 -**_ 

1. Select "Heavy adult cattle" type from Type dropdown
2. Enter "-50" for Number of Cows 
3. Hit "Add Cow" button

_**Expected Result:**_ 

API response is "undefined" and an error message is shown with a link to API containing rules.

_**Step 5-**_ 

1. Add new cow type
2. Enter name = "@" and Weight = 50
3. Hit "Add Type" button.

_**Expected Result:**_ 

API response is "undefined" and an error message is shown with a link to API containing rules.

_**Step 6-**_ 

1. Select "Heavy adult cattle" type and cows = -2
2. Select "Average adult cattle" type and cows = -1
3. Hit "Add Cow" button.

_**Expected Result:**_ 

API response is "undefined" and an error message is shown with a link to API containing rules.

_**Step 7-**_ 

Select the first cow type and remove

_**Expected Result:**_ 

Type = Heavy adult cattle successfully removed