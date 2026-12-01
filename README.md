# Recommend a symptom from historical data

> A FastAPI service and Jupyter notebook that suggest more symptoms to a user, based on the symptoms that past patients reported together.

## Overview

This project suggests more symptoms to a user, based on the symptoms that past patients reported together.

The user gives their gender, age, and current symptoms. The system suggests other symptoms that patients with matching symptoms reported.

## Objectives

The goal is a symptom recommender built from historical patient data. When a user enters personal details and their symptoms, the system shows symptoms that similar past patients also reported.

## Key Features

- Data preparation in a notebook: encodes gender, splits search terms into a symptom list, and saves a clean CSV.
- Basic recommender: suggests up to 5 symptoms from past patients who share at least one symptom with the user. The API and the notebook both have it.
- Advanced recommender (notebook only): groups patients into 5 clusters with `KMeans` and suggests symptoms from the user's cluster.
- REST API: one endpoint, `POST /recommend`, with Swagger UI for test requests.

## Architecture

```text
patient_symptoms.csv
  -> symptom-recommender.ipynb (data preparation)
  -> preprocessed_data.csv
  -> recommender.py (basic recommender, loads the CSV at import)
  -> api_main.py (FastAPI app, POST /recommend)
```

The advanced recommender lives only in `symptom-recommender.ipynb`. The API does not include it.

## System Workflow

### Data preparation (notebook)

`symptom-recommender.ipynb` prepares the data:

1. Loads `patient_symptoms.csv`: 1,000 patient records with gender, age, a symptom summary, and search terms.
2. Encodes gender: male is `0`, female is `1`.
3. Splits the comma-separated `search_term` column into a list of unique symptoms.
4. Counts the 10 most common symptoms.
5. Saves gender, age, and the symptom list to `preprocessed_data.csv`.

### Basic recommender (API and notebook)

1. Finds past patients who share at least one symptom with the user.
2. Collects all symptoms from those patients.
3. Removes the symptoms the user already gave.
4. Returns up to 5 of the remaining symptoms.

### Advanced recommender (notebook only)

1. Turns each symptom list into a binary vector with `MultiLabelBinarizer`, and adds gender and age.
2. Groups the patients into 5 clusters with `KMeans`.
3. Puts the user into a cluster and suggests symptoms from patients in the same cluster.

## Tech Stack

- Python 3.9 or later
- FastAPI (REST API) and Uvicorn (API server)
- pandas (data handling)
- scikit-learn (`MultiLabelBinarizer` and `KMeans`, in the notebook)
- Jupyter Notebook

`requirements.txt` lists the packages without version pins.

## Quick Start

1. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

2. Start the API server from the repository root. `recommender.py` loads `preprocessed_data.csv` from the current folder:

   ```bash
   uvicorn api_main:app --reload
   ```

3. Open http://127.0.0.1:8000/docs in your browser. Swagger UI lets you send test requests: select **Try it out**, enter the JSON body, and select **Execute**.

To run the data preparation and the advanced recommender, open the notebook:

```bash
jupyter notebook symptom-recommender.ipynb
```

## Configuration

The project uses no environment variables.

The recommender reads `preprocessed_data.csv` from the current folder. The number of suggestions is fixed at 5 in `api_main.py`.

## Usage

`api_main.py` is a FastAPI app with one endpoint:

| Method | Path | Body | Response |
| --- | --- | --- | --- |
| POST | `/recommend` | `gender` (text), `age` (number), `symptoms` (list of text) | `{"recommendations": [...]}` with up to 5 symptoms |

The API maps `"male"` to `0` and any other gender value to `1`. Symptom names must match the names in the dataset exactly. Most names are in Thai.

### Example

`POST /recommend` request:

```json
{
  "gender": "female",
  "age": 30,
  "symptoms": ["ไอ", "มีเสมหะ"]
}
```

Response. The symptoms come from the dataset, but this list is made up. The real list and its order can change. See [Known Limitations](#known-limitations).

```json
{
  "recommendations": ["เจ็บคอ", "น้ำมูกไหล", "ไข้", "คัดจมูก", "เสมหะไหลลงคอ"]
}
```

Translations of the symptom names:

| Symptom | English |
| --- | --- |
| `ไอ` | cough |
| `มีเสมหะ` | has phlegm |
| `เจ็บคอ` | sore throat |
| `น้ำมูกไหล` | runny nose |
| `ไข้` | fever |
| `คัดจมูก` | stuffy nose |
| `เสมหะไหลลงคอ` | phlegm running down the throat |

## Project Structure

```text
api_main.py                  FastAPI app with POST /recommend
recommender.py               Basic recommender used by the API
symptom-recommender.ipynb    Data preparation, basic and advanced recommenders
patient_symptoms.csv         Raw patient data (1,000 rows)
preprocessed_data.csv        Gender, age, and symptom list (1,000 rows)
requirements.txt             Python packages
```

The repository also tracks a `__pycache__/` folder with compiled Python files and a `docs/` folder.

## Testing & Evaluation

This repo has no automated tests. The notebook runs both recommenders on one sample input and prints the result. It does not measure recommendation quality.

## Deployment

There is no deployment setup; the API runs locally with Uvicorn only.

## Monitoring & Observability

The code has no logging, metrics or health endpoint.

## Security

- The API has no authentication.
- The API does not validate input beyond the field types in `InputData`. An empty symptom list returns an empty list.
- `recommender.py` and the notebook call `eval()` on CSV content. Use only CSV files you trust.
- `patient_symptoms.csv` and `preprocessed_data.csv` contain patient symptom records. Handle them as personal health data.

## Troubleshooting

- **The API cannot find `preprocessed_data.csv`.** Start Uvicorn from the repository root. `recommender.py` loads the file from the current folder.
- **The API returns an empty list.** Symptom names must match the dataset names exactly, and most are in Thai. An empty symptom list also returns an empty list.

## Known Limitations

- The API ignores gender and age. `recommend_symptoms()` accepts them but matches on symptoms only.
- The results are not sorted by how often symptoms occur together. The code removes duplicates before it counts, so every symptom has a count of 1. The 5 symptoms returned are an arbitrary subset, and they can change after a server restart.
- The advanced recommender in the notebook has the same counting problem. It also uses raw age next to 0 and 1 symptom values, so age has a large effect on the clusters.
- A user who shares one common symptom, such as a cough, matches many patients. The suggestions can then include unrelated symptoms.
- Symptom names must match exactly. Some dataset entries join two symptoms without a separator.
- `recommender.py` and the notebook call `eval()` on CSV content. Use only CSV files you trust.
- The API does not validate input. An empty symptom list returns an empty list.
- This project is not a medical tool. Do not use it to make health decisions.

## Contributing

This is a personal project. Open an issue to report a bug or suggest a change.

## Documentation

- This README.
- Interactive API docs: http://127.0.0.1:8000/docs while the server runs.
- Portfolio: https://suphanut.pages.dev

## License & Ownership

This repository has no licence file, so default copyright applies.

`patient_symptoms.csv` and `preprocessed_data.csv` contain patient symptom records. The repository does not say where this data comes from or under what terms you can use it.

Maintained by fluke-suphanut.
