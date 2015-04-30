**Summary:** Using FarmBuild Nutrient Calculator to calculate the weighted average for fertilizer purchased (Dried & Wet)

**Environment:** QA Test environment, Existing calculator environment

**Description:** The user is able to calculate the total and weighted average % for N, P, K, S, ME, N, P, K, S and total ME using the 'Farm Build Nutrient Calculator' by providing an range of fertilizer purchased "Types".

**Pre-Condition:** New data load

**Steps to Complete:**

_**Step 1-**_ Select a Fertilizer Purchased Type to be "DAP"

_**Expected Result-**_

1. Wet Weight pre-selected

2. N (%) = 18

3. P (%) = 20

4. K (%) = 0

5. S (%) = 1.6


_**Step 2 -**_
Enter 1000 kg/year as Amount Purchased

_**Expected Result-**_

1. Wet weight Purchased = 1000

2. N (kg) = 180000

3. P (kg) = 200000

4. K (kg) = 0

5. S (kg) = 16000

7. Weighted average: total = 1000

8. Weighted average: amount purchased = 1000

9. Weighted average: N (%) = 18

10. Weighted average: P (%) = 20

11. Weighted average: K (%) = 0.00

12. Weighted average: S (%) = 1.60

14. Weighted average: N (kg) = 180,000

15. Weighted average: P (kg) = 200,000

16. Weighted average: K (kg) = 0

17. Weighted average: S (kg) = 16,000


_**Step 3-**_ Select a fertilizer purchased Type to be "Hay Blend", enter weight (200), select dry and hit calculate.

_**Expected Result-**_

1. Dry Matter Weight: 200

2. weight: 200

3. Nitrogen In Kg: 26800

4. Nitrogen Percentage: 13.4

5. Potassium Percentage: 23.8

6. Potassium In Kg: 47600

7. Phosphorus In Kg: 4.5

8. Phosphorus Percentage: 9000

9. Sulphur In Kg: 9400

10. Sulphur Percentage: 4.7


_**Step 4-**_

1. Add a new row

2. Select a  fertilizer purchased Type to be "Shed bedding"

3. Enter 200 kg/year as Amount Purchased

4. Select "Dry Weight"


_**Expected Result-**_

1. Amount Purchased = 200.0

2. N (%) = 0.21

3. P (%) = 0.06

4. K (%) = 0.24 

5. S (%) = 0.04

7. N (kg) = 420

8. P (kg) = 120

9. K (kg) = 480

10. S (kg) = 80

12. Weighted average: total = 1,400.00

13. Weighted average: amount purchased = 1,400.00

14. Weighted average: N (%) = 14.80

15. Weighted average: P (%) = 14.94

16. Weighted average: K (%) = 3.43

17. Weighted average: S (%) = 1.82

19. Weighted average: N (kg) = 207,220

20. Weighted average: P (kg) = 209,120

21. Weighted average: K (kg) = 48,080

22. Weighted average: S (kg) = 25,480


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
1. DAP line item remains

2. Hay Blend item remains

3. Shed bedding removed

7. Weighted average: total = 1200

8. Weighted average: amount purchased = 1200

9. Weighted average: N (%) = 17.23

10. Weighted average: P (%) = 17.42

11. Weighted average: K (%) = 3.97

12. Weighted average: S (%) = 2.12

14. Weighted average: N (kg) = 206,800

15. Weighted average: P (kg) = 209,000

16. Weighted average: K (kg) = 47,600

17. Weighted average: S (kg) = 25,400


_**Step 9-**_ 

1 - Current count is 30

2 - Add a new fertilizer purchased type, enter values as follow:

2.1. Name = 'New Fertilizer Type 1'

2.2. Dry Matter Percentage = 11.3

2.3. Nitrogen Percentage = 1.2

2.4. Phosphorus Percentage = 0.8

2.5. Potassium Percentage = 19.6

2.6. Sulphur Percentage = 6

2.7. Metabolisable Energy Percentage = 100


_**Expected Result-**_

1. Fertilizer purchased types count is increased by 1.

2. Count updated to 31


_**Step 10-**_ 

1 - Remove 4th fertilizer purchased type within the list (with index 3)

2 - Current Count is 31


_**Expected Result-**_

1. Fertilizer purchased types count is decreased by 1.

2. Count updated to 30