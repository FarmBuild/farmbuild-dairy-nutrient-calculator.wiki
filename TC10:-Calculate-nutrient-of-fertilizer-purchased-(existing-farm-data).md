**Summary:** Using FarmBuild Nutrient Calculator to verify the nutrient for fertilizer purchased based on existing farm data

**Environment:** QA Test environment, Existing calculator environment

**Description:** Load xml and verify the calculated total and weighted average % & kgs for N, P, K, S, ME,and total ME against the existing 'Farm Build Nutrient Calculator > Fertilizer purchased' 

**Pre-Condition:** 

A4N - farm34 
NMTP basic data

**Steps to Complete:**

_**Step 1 -**_

Load data file

_**Expected Result -**_

1. Data loaded successfully

2. "DAP" type selected with the following data:

a. Amount purchased = 4

b. Basis = Dry Weight

c. Amount purchased = 4.0

d. N % = 18

e. p % = 20

f. K % = 0

g. S % = 1.6

h. N Kg = 720

i. p Kg = 800

j. k Kg = 0

k. S kg = 64


3. "Superphosphate (Super)" type selected with the following data:

a. Amount purchased = 13

b. Basis = Dry Weight

c. Amount purchased = 13.0

d. N % = 0

e. p % = 8.8

f. K % = 0

g. S % = 11

h. N Kg = 0

i. p Kg = 1144

j. k Kg = 0

k. S kg = 1430


4. "Urea" type selected with the following data:
- Amount purchased = 11
- Basis = Dry Weight
- Amount purchased = 11
- N % = 46
- p % = 0
- K % = 0
- S % = 0
- N Kg = 5060
- p Kg = 0
- k Kg = 0
- S kg = 0

5. Weighted Average:
- Total = 28
- N % = 20.64
- p % = 6.94
- K % = 0.00
- S % = 5.34
- N Kg = 5,780
- p Kg = 1,944
- k Kg = 0
- S kg = 1,494