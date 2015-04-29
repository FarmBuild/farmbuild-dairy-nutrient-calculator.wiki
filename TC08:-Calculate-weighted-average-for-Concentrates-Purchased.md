**Summary:** Using FarmBuild Nutrient Calculator to calculate the weighted average for Concentrates Purchased (Dried & Wet)

**Environment:** QA Test environment, Existing calculator environment

**Description:** The user is able to calculate the total and weighted average % for N, P, K, S, ME, N, P, K, S and total ME using the 'Farm Build Nutrient Calculator' by providing an range of "Types" for Concentrates Purchased.

**Pre-Condition:**
New data load

**Steps to Complete:**

_**Step 1-**_ Select a Concentrates Type to be "Barley Grain"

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

1. Wet Amount Purchased = 1000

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


_**Step 3-**_ Select a Concentrates Type to be "Average Concentrate", enter weight (1000), select wet and hit calculate.

_**Expected Result-**_

1. Wet Matter Weight: 760.0

2. weight: 1000

3. Nitrogen In Kg: 29488

4. Nitrogen Percentage: 3.88

5. Potassium Percentage: 0.74

6. Potassium In Kg: 5624

7. Phosphorus In Kg: 4864

8. Phosphorus Percentage: 0.64

9. Sulphur In Kg: 2432

10. Sulphur Percentage: 0.32

11. ME In Kg: 9591200

12. ME Percentage: 


_**Step 4-**_

1. Add a new row

2. Select a Concentrates Type to be "Fruit"

3. Enter 200 kg/year as Amount Purchased

4. Select "Dry Weight"


_**Expected Result-**_

1. Amount Purchased = 200.0

2. N (%) = 2.74

3. P (%) = 0.5

4. K (%) = 3.66 

5. S (%) = 0.21

6. ME (%) = 11.6

7. N (kg) = 5480

8. P (kg) = 1000

9. K (kg) = 7320

10. S (kg) = 420

11. ME Purchased (kg) = 2320000

12. Weighted average: total = 1200

13. Weighted average: amount purchased = 960

14. Weighted average: N (%) = 3.64

15. Weighted average: P (%) = 0.61

16. Weighted average: K (%) = 1.35

17. Weighted average: S (%) = 0.30

18. Weighted average: ME (%) = 1240.7

19. Weighted average: N (kg) = 34968

20. Weighted average: P (kg) = 5864

21. Weighted average: K (kg) = 12944

22. Weighted average: S (kg) = 2,852

23. Weighted average: Total ME = 11,911,200


_**Step 5-**_ Enter "ABC" as Amount Purchased

_**Expected Result-**_

 API response is "undefined" and an error message is shown with a link to API containing rules.


_**Step 6-**_ Enter "!@#$%" as Amount Purchased

_**Expected Result-**_

 API response is "undefined" and an error message is shown with a link to API containing rules.


_**Step 7-**_ Enter "-1" as Amount Purchased

_**Expected Result-**_

 API response is "undefined" and an error message is shown with a link to API containing rules.


_**Step 8-**_ Delete the last row

_**Expected Result-**_

1. Barley Grain line item remains

2. Average concentrate line item remains

3. Fruit line item removed

4. Wet Matter Weight: 960

2. weight: 1200

3. Nitrogen In Kg: 34,968

4. Nitrogen Percentage: 3.64

5. Potassium Percentage: 1.35

6. Potassium In Kg: 12944

7. Phosphorus In Kg: 5864

8. Phosphorus Percentage: 0.61

9. Sulphur In Kg: 2852

10. Sulphur Percentage: 0.30

11. ME In Kg: 11,911,200

12. ME Percentage: 


_**Step 9-**_ 

1 - Current count is 25

2 - Add a new Concentrates type, enter values as follow:

2.1. Name = 'New Concentrates Type 1'

2.2. Dry Matter Percentage = 0.8

2.3. Nitrogen Percentage = 2

2.4. Phosphorus Percentage = 0.3

2.5. Potassium Percentage = 2.1

2.6. Sulphur Percentage = 0.4

2.7. Metabolisable Energy Percentage = 9



_**Expected Result-**_

1. Concentrates types count is increased by 1.

2. Count updated to 26


_**Step 10-**_ 

1 - Remove 4th Concentrates type within the list (with index 3)

2 - Current Count is 26


_**Expected Result-**_

1. Concentrates types count is decreased by 1.

2. Count updated to 25