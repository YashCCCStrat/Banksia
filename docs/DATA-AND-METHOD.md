# Data and method

This note records where every number in Banksia Drive comes from, how it was calculated and how far it can be trusted.

## 1. Source data

- File: `Transport_and_Mobility_Dataset.xlsx`, sheet "03 Mobility Survey" (not included in this repository).
- 500 responses, one row each. No missing values and no duplicate response IDs.
- The city and the survey are fictional (a workshop exercise for the "City of Banksia").

| Column | Values |
|---|---|
| Response ID | MB001 to MB500 |
| Age group | 18-34, 35-54, 55-69, 70+ |
| Area | Banksia Central, Greendale, North Banksia, Outer Banksia, Rivergum |
| Main travel mode | Car driver, Car passenger, Public transport, Walk, Cycle |
| Typical trip time | under 15, 15-30, 31-45, 46-60, 60+ minutes |
| Accessibility need | Yes or No |
| Cycling safety | 1 to 5 |
| Public transport satisfaction | 1 to 5 |
| Congestion satisfaction | 1 to 5 |
| Top transport priority | Public transport, Road capacity, Safer crossings, Cycling, Walking |
| Comment | five fixed sentences (see below) |

## 2. Data quality findings (read these first)

1. **The Comment column adds nothing.** It has only five distinct values ("Priority for me is public transport." and so on) and they match the priority column on every row.
2. **The three rating questions are almost uncorrelated** with each other (r between -0.01 and 0.08).
3. **Ratings do not vary by the obvious groups.** Cyclists rate cycling safety no differently from drivers (p about 0.85). Public transport users rate public transport about the same as drivers do (3.03 against 2.97).
4. **37 respondents gave the same score on all three ratings** (straight-lining). This is worth a look but is not proof of bad data.
5. Taken together, the data looks synthetic. That is acceptable for a workshop, and it is the reason the page leads with a "Read this first" card.

## 3. Respondent profile

| Group | Count | Share |
|---|---|---|
| Age 18-34 | 127 | 25.4% |
| Age 35-54 | 199 | 39.8% |
| Age 55-69 | 116 | 23.2% |
| Age 70+ | 58 | 11.6% |
| Banksia Central | 113 | 22.6% |
| Rivergum | 109 | 21.8% |
| Greendale | 99 | 19.8% |
| North Banksia | 94 | 18.8% |
| Outer Banksia | 85 | 17.0% |
| Car driver | 280 | 56.0% |
| Public transport | 73 | 14.6% |
| Walk | 67 | 13.4% |
| Car passenger | 44 | 8.8% |
| Cycle | 36 | 7.2% |
| Accessibility need: Yes | 48 | 9.6% |
| Accessibility need: No | 452 | 90.4% |

Trip time: 15-30 minutes 150, 31-45 minutes 125, 46-60 minutes 90, 60+ minutes 72, under 15 minutes 63.

## 4. Priorities

### Overall

| Priority | Count | Share | 95% margin |
|---|---|---|---|
| Public transport | 143 | 28.6% | ±4.0 |
| Road capacity | 127 | 25.4% | ±3.8 |
| Safer crossings | 98 | 19.6% | ±3.5 |
| Cycling | 70 | 14.0% | ±3.0 |
| Walking | 62 | 12.4% | ±2.9 |

Public transport against road capacity: an exact binomial test on 143 against 127 gives p of about 0.36, so the two are not statistically separable.

### By main travel mode (the strong pattern)

Counts (rows are travel modes):

| Mode | Cycling | Public transport | Road capacity | Safer crossings | Walking | Total |
|---|---|---|---|---|---|---|
| Car driver | 31 | 69 | 110 | 40 | 30 | 280 |
| Car passenger | 13 | 7 | 5 | 14 | 5 | 44 |
| Cycle | 9 | 5 | 5 | 11 | 6 | 36 |
| Public transport | 5 | 46 | 1 | 13 | 8 | 73 |
| Walk | 12 | 16 | 6 | 20 | 13 | 67 |

Row percentages (used for the bar charts on the cards):

| Mode | Cycling | Public transport | Road capacity | Safer crossings | Walking |
|---|---|---|---|---|---|
| Car driver | 11 | 25 | 39 | 14 | 11 |
| Car passenger | 30 | 16 | 11 | 32 | 11 |
| Cycle | 25 | 14 | 14 | 31 | 17 |
| Public transport | 7 | 63 | 1 | 18 | 11 |
| Walk | 18 | 24 | 9 | 30 | 19 |

Chi-square test of mode against priority: p below 0.001.

Combined "walking, cycling or safer crossings" share (Priority 2 chart): car drivers 101 of 280 (36%), car passengers 32 of 44 (73%), cyclists 26 of 36 (72%), public transport users 26 of 73 (36%), walkers 45 of 67 (67%). Across all 220 non-drivers the share is 59%.

Drivers choosing public transport or road capacity: 179 of 280 (64%).

### By area

| Area (n) | Cycling | Public transport | Road capacity | Safer crossings | Walking |
|---|---|---|---|---|---|
| Banksia Central (113) | 10% | 25% | 27% | 24% | 15% |
| Greendale (99) | 11% | 23% | 29% | 19% | 17% |
| North Banksia (94) | 17% | 33% | 15% | 23% | 12% |
| Outer Banksia (85) | 18% | 28% | 28% | 16% | 9% |
| Rivergum (109) | 16% | 34% | 28% | 15% | 8% |

Chi-square test of area against priority: p about 0.21 (not significant). With 85 to 113 respondents per area, any single percentage has a margin of about ±10 points, and the intervals overlap. For example, public transport in Rivergum is 34% with a 95% Wilson interval of 26 to 43%.

### By age group and accessibility need

- Age against priority: p about 0.76 (not significant).
- Accessibility need against priority: p about 0.62 (not significant). Of the 48 people with an accessibility need, 12 chose safer crossings (25%, interval 15 to 39%). The 70+ group (n = 58) has 22 choosing walking or crossings (38%, interval 27 to 51%), against 32% overall.

### Do ratings predict priorities?
- People who rate public transport 1 or 2 choose it as their top priority 32% of the time, against 27% for others (p about 0.31).
- People who rate cycling safety 1 or 2 choose cycling 17% of the time, against 11% for others (p about 0.06, borderline).

So stated priorities and satisfaction ratings measure different things.

## 5. Ratings

| Question | Average | Rated 1 or 2 | Rated 4 or 5 |
|---|---|---|---|
| Cycling safety | 2.50 | 50% | 16% |
| Public transport satisfaction | 3.03 | 32% | 35% |
| Congestion satisfaction | 2.89 | 35% | 28% |

Score distributions: cycling safety 1 (88), 2 (163), 3 (171), 4 (68), 5 (10). Public transport 1 (34), 2 (126), 3 (166), 4 (138), 5 (36). Congestion 1 (44), 2 (130), 3 (187), 4 (114), 5 (25).

Area averages for public transport satisfaction: Banksia Central 2.99, Greendale 3.10, North Banksia 3.13, Outer Banksia 2.73, Rivergum 3.17. Kruskal-Wallis across areas gives p of about 0.035, and Outer Banksia against all other areas gives p of about 0.003 (Mann-Whitney).

## 6. Outer Banksia in detail

| Measure | Outer Banksia | Other areas |
|---|---|---|
| Mainly drive | 73% (interval 63 to 81%) | 50 to 55% |
| Mainly walk | 4% | 13 to 20% |
| Trips of 46 minutes or longer | 40% (interval 30 to 51%) | 28 to 35% |
| Rate public transport 1 or 2 | 46% | 29% |
| Public transport satisfaction | 2.73 | 3.09 |

Cautions
- The overall area-by-mode chi-square is p of about 0.11, so the high car share is indicative, not firm.
- Within Outer Banksia, 62 of 85 respondents mainly drive and only 9 use public transport. The average public transport rating among drivers is 2.71 and among the 9 users is 3.00. The low score therefore mostly reflects drivers' views of a service they do not use. The survey cannot say whether frequency, coverage or reliability is the problem.

## 7. Methods used

- Percentages with 95% margins: normal approximation for overall figures and Wilson intervals for small groups.
- Categorical comparisons: chi-square test of independence.
- Ratings across groups: Kruskal-Wallis (several groups) and Mann-Whitney (two groups).
- Priority gap between the top two choices: exact binomial test.
- Multiple comparisons: about 15 tests were run, so one or two results below p = 0.05 would be expected by chance. Only the travel-mode pattern is strong enough (p below 0.001) to be treated as a finding.
- Small groups: anything under about 30 to 50 respondents is labelled indicative.

## 8. How the three priorities were chosen

The workshop asks for three balanced strategic mobility priorities across walking, cycling, public transport, cars and roads, and safer crossings. The set used here is a judgement, supported by the evidence above:

1. **Public transport** is the most-chosen priority and the Outer Banksia gap is the clearest area-level difference.
2. **Safer crossings and active travel** groups three categories (crossings, cycling, walking) because they are chosen mainly by people who do not drive and because cycling safety is the worst-rated item. Combined they are the largest block (46%), but each alone trails public transport.
3. **Targeted road performance** is drivers' top priority and drivers are 56% of respondents. A balanced set should not ignore the mode most people use.

An alternative set keeps cycling as its own priority and drops road performance. It was rejected because it leaves the largest group (drivers) without a priority and because only 14% chose cycling as their top priority, even though it has the lowest satisfaction.

## 9. Corrections made along the way

- An early pass tested priority by area, age and accessibility need but not by travel mode. Testing mode (the "look at it another way" step) found the strongest pattern in the data and changed how the priorities are framed: as two publics with different needs, not one ranked list.
- An early statement that Outer Banksia's car use "holds up" was softened to "indicative", because the overall area-by-mode test is p of about 0.11.

## 10. What a survey cannot show

Land use, density, network layout, service levels, true population counts, and the reasons behind a score. To go further, weight the sample to census figures by age and area, add hard data (traffic counts, public transport patronage, crash and pedestrian counts, census journey-to-work), and ask users and non-users of public transport separately why they rate it as they do.
