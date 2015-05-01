**Summary:** Using FarmBuild Nutrient Calculator to calculate nutrient imported on to the farm in cows

**Environment:** QA Test environment, Existing calculator environment

**Description:** The user is able to calculate cows purchased nutrient summaries using the 'Farm Build Nutrient Calculator' by providing an array of cows.

**Pre-Condition:**

**Steps to Complete:**

_**Step 1-**_ 

1. Select "Heavy adult cattle" type from Type dropdown, enter 2 for Number of Cows and hit "Add Cow" button and then "Calculate nutrient" button

2. 1. Select "Average adult cattle" type from Type dropdown, enter 1 for Number of Cows and hit "Add Cow" button and then "Calculate nutrient" button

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


_**Step 2-**_ Add new cow type, by providing name = Test and Weight = 100 and hitting "Add Type" button.
_**Expected Result:**_ Table should be updated with new type
* name: Test
* weight: 100
As the last record in table


_**Step 3-**_ Add new cow type and Using new cow type for calculating nutrient, user enters name = Test and Weight = 100 and hits "Add Type" button.
Then he Selects "Test" type from Type dropdown, enter 1 for Number of Cows and hit "Add Cow" button
and then "Calculate nutrient" button.

_**Expected Result:**_ Table should be updated with new type
* name: Test
* weight: 100
As the last record in table and

Cows Table should be updated with a new record that shows added cows
* Type: Heavy adult cattle
* Number of Cows: 1
* Average weight (kg): 100
* Total weight (kg): 100

summary should be updated with nutrient values
* Number of Cows: 1
* Total weight (Kg): 100,
* Phosphorus (Kg): 0.72,
* Potassium (Kg): 0.20,
* Sulphur (Kg): 0.80,
* Nitrogen (Kg): 2.80

_**Step 4 -**_ Select "Heavy adult cattle" type from Type dropdown, enter "-1" for Number of Cows and hit "Add Cow" button

_**Expected Result:**_ API response is "undefined" and an error message is shown with a link to API containing rules.

_**Step 5-**_ Add new cow type, by providing name = "$Test" and Weight = 100 and hitting "Add Type" button.

_**Expected Result:**_ API response is "undefined" and an error message is shown with a link to API containing rules.

_**Step 6-**_ Add new cow type, by providing name = "Test" and Weight = -100 and hitting "Add Type" button.

_**Expected Result:**_ API response is "undefined" and an error message is shown with a link to API containing rules.