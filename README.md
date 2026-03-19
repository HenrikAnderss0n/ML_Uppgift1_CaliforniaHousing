# California Housing – ML Uppgift 1

Det här repositoryt innehåller min individuella inlämningsuppgift i kursen Machine Learning.

Jag har valt **spår B (klassificering)**. Målet är att bygga en modell som kan användas som beslutsstöd för att bedöma om ett område ser ut att vara ett **högprisområde** eller inte.

## Innehåll

Projektet innehåller:

- notebook med hela analysen
- datasetet `housing.csv`
- rapport i PDF-format
- `requirements.txt` för att kunna installera paket

## Filer

- `data/housing.csv` – dataset
- `notebooks/ML_Uppgift1_Henrik_Andersson.ipynb` – hela analysen
- `reports/ML_Uppgift1_Henrik_Andersson.pdf` – rapport i PDF
- `.gitignore` – ignorerade filer/mappar
- `README.md` – projektbeskrivning
- `requirements.txt` – installerade paket


## Kort om arbetet

I notebooken finns:

- inläsning av data
- enkel EDA
- skapande av target `high_value`
- feature engineering
- train/test split
- preprocessing med pipeline
- jämförelse mellan flera modeller
- tuning av Random Forest
- slutlig utvärdering på testdata
- felanalys
- PCA som VG-del

## Reproducerbarhet

Notebooken ska kunna köras med **Restart & Run All** utan fel.

Python-version som användes i projektet:

`Python 3.14.3`

Installera paket med:

```bash
pip install -r requirements.txt
```

Starta sedan Jupyter Notebook och öppna:

`notebooks/ML_Uppgift1_Henrik_Andersson.ipynb`

## Viktigt

I spår B används `median_house_value` bara för att skapa targetvariabeln `high_value`.

Variabeln används inte som input-feature i modellen, för att undvika data leakage.