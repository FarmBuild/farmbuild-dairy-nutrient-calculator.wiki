**Summary:** Using FarmBuild Nutrient Calculator calculate Milk Sold based on inputs(%)

**Environment:** QA Test environment, Existing calculator environment

**Description:** The user is able to calculate milk sold nutrient summaries using the 'Farm Build Nutrient Calculator' based on the percentage of fat and protein values of total milk sold (L) in a given year.

**Pre-Condition:**

**Steps to Complete:**

_**Step 1-**_ Enter input value for Milk Sold Per Year (L) = 10000. Click "Calculate by percentage" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules


_**Step 2-**_ Enter input value for Milk Sold Per Year (L) = 10000 and Milk Protein (%) = 4. Click "Calculate by percentage" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules


_**Step 3-**_ Enter input value for Milk Sold Per Year (L) = 10000 and Milk Protein (%) = 4 and Milk Fat (%) = 3.5. Click "Calculate by percentage" button

_**Expected Result:**_

1- Summary component of calculator is populated

* Milk Sold Per Year (L): 100000.00
* Milk Protein (Kg): 400.00
* Milk Protein (%): 4
* Milk Fat (Kg): 350.00
* Milk Fat (%): 3.50
* Nitrogen (Kg): 63.19
* Nitrogen (%): 0.63
* Phosphorus (Kg): 9.14
* Phosphorus (%): 0.09
* Potassium (Kg): 14.00
* Potassium (%): 0.14
* Sulphur (Kg): 6.00
* Sulphur (%): 0.06

_**Step 4 -**_ Enter input value for Milk Sold Per Year (L) = -10000 and Milk Protein (%) = 4 and Milk Fat (%) = 3.5. Click "Calculate by percentage" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules


_**Step 5-**_ Enter input value for Milk Sold Per Year (L) = 10000 and Milk Protein (%) = -4 and Milk Fat (%) = 3.5. Click "Calculate by percentage" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules

_**Step 6-**_ Enter input value for Milk Sold Per Year (L) = 10000 and Milk Protein (%) = 4 and Milk Fat (%) = -3.5. Click "Calculate by percentage" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules


_**Step 7-**_ Enter input value for Milk Sold Per Year (L) = ABC and Milk Protein (%) = 4 and Milk Fat (%) = 3.5. Click "Calculate by percentage" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules

_**Step 8-**_ Enter input value for Milk Sold Per Year (L) = 10000 and Milk Protein (%) = *&^ and Milk Fat (%) = -3.5. Click "Calculate by percentage" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules

_**Step 9-**_ Enter input value for Milk Sold Per Year (L) = 10000 and Milk Protein (%) = 4 and Milk Fat (%) = -3.55555. Click "Calculate by percentage" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules

_**Step 10-**_ Enter input value for Milk Sold Per Year (L) = 10,000 and Milk Protein (%) = 4 and Milk Fat (%) = -3.5. Click "Calculate by percentage" button

_**Expected Result:**_ Summary updated with "undefined" message and link to API containing rules