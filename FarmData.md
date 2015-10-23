<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [`nutrientCalculator` data structure](#nutrientcalculator-data-structure)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This page is describing Dairy Nutrient Calculator block in FarmData, to learn about FarmData itself visit [FarmData project wiki](https://github.com/FarmBuild/farmbuild-farmdata/wiki).

Dairy Nutrient Calculator add `nutrientCalculator` block at the root of FarmData. This block will be used to store calculated nutrient values.

# `nutrientCalculator` data structure

```json
  "nutrientCalculator": {
  "summary": {
    "milkingAreaInHa": 15,
    "averageCowWeightInKg": 850,
    "numberOfMilkingCows": 5,
    "numberOfMilkingDays": 330
  },
  "balance": {},
  "efficiency": {},
  "stockingRate": {
    "milkingArea": 0.3333333333333333,
    "wholeFarm": 0.17762143694237104
  },
  "milkProduction": {
    "milkSoldPerYearInLitre": 0,
    "milkSoldPerCowInLitre": 0,
    "milkSoldPerHectareInLitre": 0,
    "milkSoldPerCowInKg": 0,
    "milkSoldPerHectareInInKg": 0,
    "milkSoldFromImportedFeedInKg": null,
    "milkSoldFromHomeGrownFeedInKg": null
  },
  "feedBalance": {
    "homeForageConsumed": 0,
    "forageTotalFeedRatio": null,
    "supplementTotalFeedRatio": null,
    "homegrownTotalFeedRatio": null,
    "supplementHomegrownRatio": null
  },
  "milkSold": {
    "totalPerYearInLitre": 10000,
    "fatInKg": 500,
    "fatPercentage": 5,
    "proteinInKg": 5400,
    "proteinPercentage": 54,
    "nitrogenInKg": 853.0805687203792,
    "nitrogenPercentage": 8.530805687203792,
    "phosphorusInKg": 10.805,
    "phosphorusPercentage": 0.10805000000000001,
    "potassiumInKg": 14.000000000000002,
    "potassiumPercentage": 0.14,
    "sulphurInKg": 6,
    "sulphurPercentage": 0.06
  },
  "cowsCulled": {
    "cows": [
      {
        "name": "Average adult cattle",
        "numberOfCows": 2,
        "weight": 500
      }
    ],
    "numberOfCows": 2,
    "weight": 1000,
    "nitrogenInKg": 28,
    "phosphorusInKg": 7.2,
    "potassiumInKg": 2,
    "sulphurInKg": 8,
    "types": [
      {
        "name": "Heavy adult cattle",
        "weight": 650
      }
    ]
  },
  "cowsPurchased": {
    "cows": [
      {
        "name": "Heavy adult cattle",
        "numberOfCows": 4,
        "weight": 650
      }
    ],
    "numberOfCows": 4,
    "weight": 2600,
    "nitrogenInKg": 72.8,
    "phosphorusInKg": 18.72,
    "potassiumInKg": 5.2,
    "sulphurInKg": 20.8,
    "types": [
      {
        "name": "Heavy adult cattle",
        "weight": 650
      }
    ]
  },
  "fertilizersPurchased": {
    "fertilizers": [
      {
        "type": {
          "name": "Dairy manure stockpile",
          "nitrogenPercentage": 1.44,
          "phosphorusPercentage": 0.55,
          "potassiumPercentage": 1.38,
          "sulphurPercentage": 0.3,
          "dryMatterPercentage": 76.83
        },
        "weight": 564,
        "isDry": true
      }
    ],
    "weight": 564,
    "dryMatterWeight": 564,
    "nitrogenInKg": 8.121599999999999,
    "nitrogenPercentage": 1.4399999999999997,
    "phosphorusInKg": 3.1020000000000003,
    "phosphorusPercentage": 0.55,
    "potassiumInKg": 7.783199999999999,
    "potassiumPercentage": 1.38,
    "sulphurInKg": 1.692,
    "sulphurPercentage": 0.3,
    "types": [
      {
        "name": "Dairy manure stockpile",
        "nitrogenPercentage": 1.44,
        "phosphorusPercentage": 0.55,
        "potassiumPercentage": 1.38,
        "sulphurPercentage": 0.3,
        "dryMatterPercentage": 76.83
      }
    ]
  },
  "foragesPurchased": {
    "forages": [
      {
        "type": {
          "name": "Average hay",
          "nitrogenPercentage": 2.44,
          "phosphorusPercentage": 0.38,
          "potassiumPercentage": 2.29,
          "sulphurPercentage": 0.23,
          "dryMatterPercentage": 85,
          "metabolisableEnergyInMJPerKg": 9.39
        },
        "weight": 65,
        "isDry": true
      }
    ],
    "weight": 65,
    "dryMatterWeight": 65,
    "nitrogenInKg": 1.5859999999999999,
    "nitrogenPercentage": 2.44,
    "phosphorusInKg": 0.247,
    "phosphorusPercentage": 0.38,
    "potassiumInKg": 1.4885,
    "potassiumPercentage": 2.29,
    "sulphurInKg": 0.14950000000000002,
    "sulphurPercentage": 0.23000000000000004,
    "metabolisableEnergyInMJ": 610.35,
    "metabolisableEnergyInMJPerKg": 9.39,
    "types": [
      {
        "name": "Average crop",
        "nitrogenPercentage": 2.99,
        "phosphorusPercentage": 0.34,
        "potassiumPercentage": 2.68,
        "sulphurPercentage": 0.5,
        "dryMatterPercentage": 44.45,
        "metabolisableEnergyInMJPerKg": 9.75
      }
    ]
  },
  "legumes": {
    "importedEnergyConsumedInMJ": 6643.12155,
    "utilisationFactor": 75,
    "dryMatterConsumedPerHaInKg": 2790.681867346939,
    "dryMatterGrownPerHaInKg": 3720.909156462585,
    "averageNitrogenAppliedPerHaInKg": 0.5414399999999999,
    "availableNitrogenFromLegumesPerHaInKg": 30.621331037076732,
    "availableNitrogenToPasturePerHaInKg": 31.162771037076734,
    "cattleEnergyUsedInMJ": 446175.51565714285,
    "milkEnergyInMJ": 236363.81999999995,
    "milkEnergyNotSoldInMJ": 9454.552799999998,
    "milkProteinInKg": 5400,
    "milkFatInKg": 500,
    "milkSoldPerYearInLitre": 10000,
    "legumePerHaInKg": 855.8091059863946,
    "legumePercentage": 23
  },
  "concentratesPurchased": {
    "concentrates": [
      {
        "type": {
          "name": "Average grain",
          "nitrogenPercentage": 2.42,
          "phosphorusPercentage": 0.52,
          "potassiumPercentage": 1.29,
          "sulphurPercentage": 0.23,
          "dryMatterPercentage": 66.94,
          "metabolisableEnergyInMJPerKg": 11.78
        },
        "weight": 546,
        "isDry": true
      }
    ],
    "weight": 546,
    "dryMatterWeight": 546,
    "nitrogenInKg": 13.213199999999999,
    "nitrogenPercentage": 2.42,
    "phosphorusInKg": 2.8392,
    "phosphorusPercentage": 0.52,
    "potassiumInKg": 7.0434,
    "potassiumPercentage": 1.29,
    "sulphurInKg": 1.2558,
    "sulphurPercentage": 0.22999999999999998,
    "metabolisableEnergyInMJ": 6431.879999999999,
    "metabolisableEnergyInMJPerKg": 11.78,
    "types": [
      {
        "name": "Average concentrate",
        "nitrogenPercentage": 3.88,
        "phosphorusPercentage": 0.64,
        "potassiumPercentage": 0.74,
        "sulphurPercentage": 0.32,
        "dryMatterPercentage": 76,
        "metabolisableEnergyInMJPerKg": 12.62
      }
    ]
  }
}