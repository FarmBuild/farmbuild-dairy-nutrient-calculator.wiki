**Summary:** Using FarmBuild Nutrient Calculator calculate Milk Sold based on inputs(%)

**Environment:** QA Test environment, Existing calculator environment

**Description:** The user is able to calculate milk sold nutrient summaries using the 'Farm Build Nutrient Calculator' based on the percentage of fat and protein values of total milk sold (L) in a given year.

**Pre-Condition:**

**Steps to Complete:**

1. Enter input value for Milk Sold Per Year (L) = 10,000. Click "Calculate by kg" button

_**Expected Result:**_ Summary not updated


2. Enter input value for Milk Sold Per Year (L) = 10,000 and Milk Protein (%) - 10. Click "Calculate by kg" button

_**Expected Result:**_ Summary not updated


3. Enter input value for Milk Sold Per Year (L) = 10,000 and Milk Protein (%) - 10 and Milk Fat (%) - 90. Click "Calculate by kg" button

_**Expected Result: **_

1. Nutrient of Milk Sold (Kg) component of calculator is populated

* Milk Sold Per Year (L) - 10,000
* Milk Protein (Kg) - 1000
* Milk Fat (Kg) - 9000

2. Summary component of calculator is populated

* Milk Sold Per Year (L) - 10,000
* Milk Protein (Kg) - 1000
* Milk Protein (%) - 10
* Milk Fat (Kg) - 9000
* Milk Fat (%) - 9000
* Nitrogen (Kg) - 158
* Nitrogen (%) - 1.58
* Phosphorus (Kg): 105
* Phosphorus (%): 1.05
* Potassium (Kg): 14
* Potassium (%): 0.14
* Sulphur (Kg): 6
* Sulphur (%): 0.06

