**Summary:** Using FarmBuild Nutrient Calculator calculate Milk Sold based on inputs(Kg)

**Environment:** QA Test environment, Existing calculator environment

**Description:** The user is able to calculate milk sold nutrient summaries using the 'Farm Build Nutrient Calculator' based on the percentage of fat and protein values of total milk sold (L) in a given year.

**Pre-Condition:**

**Steps to Complete:**

_**Step 1-**_ Enter input value for Milk Sold Per Year (L) = 10,000. Click "Calculate by kg" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules


_**Step 2-**_ Enter input value for Milk Sold Per Year (L) = 10,000 and Milk Protein (kg) = 4. Click "Calculate by kg" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules


_**Step 3-**_ Enter input value for Milk Sold Per Year (L) = 10,000 and Milk Protein (kg) = 4 and Milk Fat (kg) = 3.5. Click "Calculate by kg" button

_**Expected Result:**_

1- Summary component of calculator is populated

* Milk Sold Per Year (L): 100000.00
* Milk Protein (Kg): 4.00
* Milk Protein (%): 0.04
* Milk Fat (Kg): 3.50
* Milk Fat (%): 0.03
* Nitrogen (Kg): 0.63
* Nitrogen (%): 0.01
* Phosphorus (Kg): 5.29
* Phosphorus (%): 0.05
* Potassium (Kg): 14.00
* Potassium (%): 0.14
* Sulphur (Kg): 6.00
* Sulphur (%): 0.06

_**Step 4 -**_ Enter input value for Milk Sold Per Year (L) = -10000 and Milk Protein (kg) = 4 and Milk Fat (kg) = 3.5. Click "Calculate by kg" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules


_**Step 5-**_ Enter input value for Milk Sold Per Year (L) = 10000 and Milk Protein (kg) = -4 and Milk Fat (kg) = 3.5. Click "Calculate by kg" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules

_**Step 6-**_ Enter input value for Milk Sold Per Year (L) = 10000 and Milk Protein (kg) = 4 and Milk Fat (kg) = -3.5. Click "Calculate by kg" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules


_**Step 7-**_ Enter input value for Milk Sold Per Year (L) = ABC and Milk Protein (kg) = 4 and Milk Fat (kg) = 3.5. Click "Calculate by kg" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules

_**Step 8-**_ Enter input value for Milk Sold Per Year (L) = 10,000 and Milk Protein (kg) = *&^ and Milk Fat (kg) = -3.5. Click "Calculate by kg" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules

_**Step 9-**_ Enter input value for Milk Sold Per Year (L) = 10000 and Milk Protein (kg) = 4 and Milk Fat (kg) = -3.55555. Click "Calculate by kg" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules

_**Step 10-**_ Enter input value for Milk Sold Per Year (L) = 10,000 and Milk Protein (kg) = 4 and Milk Fat (kg) = -3.5. Click "Calculate by kg" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules