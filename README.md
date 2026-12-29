# TextMiNER

[![DOI](https://zenodo.org/badge/712923989.svg)](https://doi.org/10.5281/zenodo.17091567)

TextMiNER uses Flair to recognize named entities in documents stored in Elasticsearch.
It saves the annotated text in `<field_name>:ner`, a standard `text` field with `index` set to `false`.
Separate `keyword` fields store the entities for filtering. These mappings require no additional Elasticsearch plugin.

## Requirements

- Python 3.10 or newer
- Elasticsearch 8 or newer

## Docker

This repository contains Docker images and a `docker-compose` file for running and testing the scripts locally. `docker-compose` requires an `.env` file, to be created next to `docker-compose.yaml`, with the following values:

```yml
ES_HOST=elasticsearch
ELASTIC_ROOT_PASSWORD={password-of-your-choice}
```

## Usage

### Environment

Before running the script, define your environment variables to set correct values for `ES_HOST` if you don't run Elasticsearch on localhost, and `API_ID`, `API_KEY` and `CERTS_LOCATION`, if you access an Elasticsearch cluster using an API key.

### Run the script (without Docker)

To annotate documents in an Elasticsearch index, change to the `code` directory (`cd code`) and run the following command:
`python process_documents.py -i {index_name} -f {field_name} -l {language_code} -o {output_dir}`

To run this for an English language corpus indexed as "test", which has text data saved in field "content", you could run
`python process_documents.py -i test -f content -l en`

### Run the script locally (with Docker)

Alternatively, running with Docker, without changing to `code` first, run
`docker-compose run --rm backend python process_documents.py -i {index_name} -f {field_name} -l {language}`
