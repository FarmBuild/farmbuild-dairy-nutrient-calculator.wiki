**Summary:** Using FarmBuild Nutrient Calculator to calculate the weighted average for Concentrates Purchased (Dried & Wet)

**Environment:** QA Test environment, Existing calculator environment

**Description:** The user is able to calculate the total and weighted average % for N, P, K, S, ME, N, P, K, S and total ME using the 'Farm Build Nutrient Calculator' by providing an range of "Types" for Concentrates Purchased.

**Pre-Condition:**

**Steps to Complete:**

_**Step 1-**_ Select a Forage Type to be "Barley Grain"

_**Expected Result-**_

1. Wet Weight pre-selected

2. N (%) = 2.05

3. P (%) = 0.37

4. K (%) = 0.54

5. S (%) = 0.15

6. ME (%) = 12.33

_**Step 2 -**_
Enter 1000 kg/year as Amount Purchased

_**Expected Result-**_

1. Dry Amount Purchased = 1000

2. N (kg) = 20500

3. P (kg) = 3700

4. K (kg) = 5400

5. S (kg) = 1500

6. ME Purchased (kg) = 12330000

7. Weighted average: total = 1000

8. Weighted average: amount purchased = 1000

9. Weighted average: N (%) = 2.05

10. Weighted average: P (%) = 0.37

11. Weighted average: K (%) = 0.54

12. Weighted average: S (%) = 0.15

13. Weighted average: ME (%) = 1233.0

14. Weighted average: N (kg) = 20500

15. Weighted average: P (kg) = 3700

16. Weighted average: K (kg) = 5400

17. Weighted average: S (kg) = 1500

18. Weighted average: Total ME = 12,330,000


_**Step 3-**_ Select a Forage Type to be "Average Concentrate", enter weight (1000), select wet and hit calculate.

_**Expected Result-**_

1. Dry Matter Weight: 444.5

2. weight: 1000

3. Nitrogen In Kg: 13.29055

4. Nitrogen Percentage: 2.99

5. Potassium Percentage: 2.6800000000000004

6. Potassium In Kg: 11.912600000000001

7. Phosphorus In Kg: 1.5112999999999999

8. Phosphorus Percentage: 0.34

9. Sulphur In Kg: 2.2225

10. Sulphur Percentage: 0.5

11. ME In Kg: 43.338750000000005

12. ME Percentage: 9.75

_**Step 4-**_

1. Add a new row

2. Select a Forage Type to be "Cereal silage"

3. Enter 200 kg/year as Amount Purchased

4. Select "Dry Weight"


_**Expected Result-**_

1. Amount Purchased = 200.0

2. N (%) = 2.02

3. P (%) = 0.35

4. K (%) = 2.02 

5. S (%) = 0.17

6. ME (%) = 9.14

7. N (kg) = 4040

8. P (kg) = 700

9. K (kg) = 4040

10. S (kg) = 340

11. ME Purchased (kg) = 1828000

12. Weighted average: total = 1200

13. Weighted average: amount purchased = 1,032.30

14. Weighted average: N (%) = 3.08

15. Weighted average: P (%) = 0.37

16. Weighted average: K (%) = 2.03

17. Weighted average: S (%) = 0.27

18. Weighted average: ME (%) = 946.25

19. Weighted average: N (kg) = 31,839

20. Weighted average: P (kg) = 3,863

21. Weighted average: K (kg) = 20,936

22. Weighted average: S (kg) = 2,754

23. Weighted average: Total ME = 9,768,142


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