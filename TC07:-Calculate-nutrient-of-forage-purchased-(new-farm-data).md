**Summary:** Using FarmBuild Nutrient Calculator to calculate the weighted average for Forage Purchased (Dried & Wet)

**Environment:** QA Test environment, Existing calculator environment

**Description:** The user is able to calculate the total and weighted average % for N, P, K, S, ME, N, P, K, S and total ME using the 'Farm Build Nutrient Calculator' by providing an range of "Types".

**Pre-Condition:** New data load

**Steps to Complete:**

_**Step 1-**_ Select a Forage Type to be "Lucerne Hay"

_**Expected Result-**_

1. Wet Weight pre-selected

2. N (%) = 3.34

3. P (%) = 0.38

4. K (%) = 2.03

5. S (%) = 0.29

6. ME (%) = 9.54

7. Dry Matter (%) = 83.23

_**Step 2 -**_
Enter 1000 kg/year as Amount Purchased and "Calculate Nutrient"

_**Expected Result-**_

1. Dry Amount Purchased = 832.3

2. Total = 1000

3. Total Dry Matter weight = 832.30

4. N (%) = 3.34

5. P (%) = 0.38

6. K (%) = 0.38

7. S (%) = 0.29

8. ME (%) = 946.25

9. N (kg) = 27.80

10. P (kg) = 3.16

11. K (kg) = 16.90

12. S (kg) = 2.41

13. Total ME = 7,940.14

_**Step 3-**_ Select a Forage Type to be "Average crop", enter weight (1000), select wet and hit calculate.

_**Expected Result-**_

1. Dry Matter Weight: 1,276.8

2. weight: 2000

3. Nitrogen In Kg: 41.09

4. Nitrogen Percentage: 3.22

5. Potassium Percentage: 0.37

6. Potassium In Kg: 28.81

7. Phosphorus In Kg: 4.67

8. Phosphorus Percentage: 0.37

9. Sulphur In Kg: 4.64

10. Sulphur Percentage: 0.36

11. ME In Kg:  9.75

12. Total ME (MJ): 12,274.02


_**Step 4-**_

1. Remove existing Type selections

2. Add a new row

3. Select a Forage Type to be "Cereal silage"

4. Enter 200 kg/year as Amount Purchased

5. Select "Dry Weight" 

6. Calculate Nutrient


_**Expected Result-**_

1. Total Dry Matter weight (Kg): 200

2. N (%) = 2.02

3. P (%) = 0.35

4. K (%) = 0.35 

5. S (%) = 0.17

6. N (kg) = 4.04

7. P (kg) = 0.70

8. K (kg) = 4.04

9. S (kg) = 0.34

10. Total Metabolisable Energy (MJ): 1,828.00


_**Step 5-**_ Enter "ABC" as Amount Purchased

_**Expected Result-**_

 API response is "undefined" and an error message is shown with a link to API containing rules.


_**Step 6-**_ Enter "!@#$%" as Amount Purchased

_**Expected Result-**_

 API response is "undefined" and an error message is shown with a link to API containing rules.


_**Step 7-**_ Enter "-1" as Amount Purchased

_**Expected Result-**_

 API response is "undefined" and an error message is shown with a link to API containing rules.


_**Step 8-**_ Delete a row

_**Expected Result-**_
1. Amount Purchased = 832.3

2. N (kg) = 27799

3. P (kg) = 3163

4. K (kg) = 16896

5. S (kg) = 2414

6. ME Purchased (kg) = 7940142

7. Weighted average: total = 1000

8. Weighted average: amount purchased = 832.30

9. Weighted average: N (%) = 3.34

10. Weighted average: P (%) = 0.38

11. Weighted average: K (%) = 2.03

12. Weighted average: S (%) = 0.29

13. Weighted average: ME (%) = 946.25

14. Weighted average: N (kg) = 27,799

15. Weighted average: P (kg) = 3,163

16. Weighted average: K (kg) = 16,896

17. Weighted average: S (kg) = 2,414

18. Weighted average: Total ME = 7,940,142


_**Step 9-**_ 

1 - Current count is 32 

2 - Add a new forage type, enter values as follow:

2.1. Name = 'New Forage Type 1'

2.2. Dry Matter Percentage = 0.8

2.3. Nitrogen Percentage = 2

2.4. Phosphorus Percentage = 0.3

2.5. Potassium Percentage = 2.1

2.6. Sulphur Percentage = 0.4

2.7. Metabolisable Energy Percentage = 9



_**Expected Result-**_

1. Forage types count is increased by 1.

2. Count updated to 33


_**Step 10-**_ 

1 - Remove 4th Forage type within the list (with index 3)

2 - Current Count is 32


_**Expected Result-**_

1. Forage types count is decreased by 1.

2. Count updated to 31