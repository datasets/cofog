<a className="gh-badge" href="https://datahub.io/core/cofog"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

The UN puts golf courses, zoos and the pay of clergy in the same box of government spending. It has 10 boxes in all, from defence to social protection, split into 69 groups and 109 classes. The full COFOG classification in English, French and Spanish, with explanatory notes in English.

This is the 1999 edition, still the current one in December 2026. The UN is revising it and plans to submit the new version for approval in 2028.

COFOG is defined by the United Nations Statistics Division to classify the purpose of government outlays, such as consumption, investment and transfers.

These functions are designed to be general enough to apply to the government of different countries. The accounts of each country in the United Nations are presented under these categories. The value of this is that the accounts of different countries can be compared.

## Preparation

To prepare and process the COFOG data, follow these steps:

```bash
# Clone the repository
git clone https://github.com/datasets/cofog.git
cd cofog

# Run make to process everything
make all
```

This will:
1. Install required dependencies
2. Download and process explanatory notes
3. Extract descriptions in multiple languages
4. Merge all data into a single CSV file

The final merged dataset will be available at `data/cofog.csv`.

## Data

The codes and names come from the UN Statistics Division's files in [English](https://unstats.un.org/unsd/classifications/Econ/Download/In%20Text/COFOG_english_structure.txt), [French](https://unstats.un.org/unsd/classifications/Econ/Download/In%20Text/cofog_French_structure.zip) and [Spanish](https://unstats.un.org/unsd/classifications/Econ/Download/In%20Text/cofog_spanish_structure.zip). The explanatory notes come from the [English COFOG document](https://www.ksh.hu/docs/osztalyozasok/cofog/cofog_tartalom_eng.docx) on the site of the Hungarian Central Statistical Office. They are extracted with the scripts in the `scripts` directory.

Every one of the 109 classes has a note. Most functions and groups have none, because the document gives only their heading.

## License

No license specified but factual data and extraction and normalization of the csv file has been done by the Maintainer who places the material in the Public Domain under the PDDL.

