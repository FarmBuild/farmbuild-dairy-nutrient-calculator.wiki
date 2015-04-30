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

1- Data loaded successfully

2- "DAP" type selected with the following data:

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



3- "Superphosphate (Super)" type selected with the following data:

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




4- "Urea" type selected with the following data:

a. Amount purchased = 11

b. Basis = Dry Weight

c. Amount purchased = 11

d. N % = 46

e. p % = 0

f. K % = 0

g. S % = 0

h. N Kg = 5060

i. p Kg = 0

j. k Kg = 0

k. S kg = 0



5- Weighted Average:

a. Total = 28

b. N % = 20.64

c. p % = 6.94

d. K % = 0.00

e. S % = 5.34

f. N Kg = 5,780

g. p Kg = 1,944

h. k Kg = 0

i. S kg = 1,494