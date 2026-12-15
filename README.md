---
title: AI Support Ticket Analyzer
emoji: 🎫
colorFrom: blue
colorTo: green
sdk: docker
app_port: 7860
pinned: false
---

# AI Support Ticket Analyzer

Reads an English support message and returns sentiment, people/organizations/locations, and a suggested reply. Uses pretrained Hugging Face models locally; no paid inference API or fine-tuning.

## Run locally

Use Python 3.11 and a virtual environment. The first startup downloads model weights and needs internet access.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

On Windows, activate with `.venv\Scripts\activate` instead. Open http://127.0.0.1:8000/docs after startup completes. For development only, `uvicorn main:app --reload` also works. Use a single worker to avoid duplicate model memory.

## Models

| Task | Model |
|---|---|
| Binary sentiment | distilbert/distilbert-base-uncased-finetuned-sst-2-english |
| NER | dslim/bert-base-NER |
| Reply generation | google/flan-t5-base |

Pipelines load once per process through FastAPI lifespan. `aggregation_strategy="simple"` groups NER subword predictions, serving the task sheet's grouped-entity purpose. Only PER, ORG and LOC spans are returned as strings. Transformers is pinned to a 4.x release supporting the task sheet's text2text-generation pipeline.

## API

- GET `/health`: returns `{"status":"ok"}` when the server has started.
- POST `/analyze`: JSON `{"ticket_id":1,"message":"My order is late."}`. ticket_id is optional and defaults to 1.
- POST `/analyze-batch`: JSON `["My order is late.","Thanks for your help!"]`. Accepts 1–20 strings; IDs are numbered within that request.
- `/docs`: interactive Swagger UI. `/colab-docs`: equivalent UI with a relative OpenAPI URL for Colab's proxy.

Responses contain ticket_id, message, sentiment, confidence, entities, suggested_reply. Empty/blank messages, messages over 2000 characters, or inputs exceeding any model's 512-token context are rejected with HTTP 422. Batch processing is sequential and may take time on CPU. There is no database, authentication, or permanent ticket-ID allocation in this demo.

## Process the CSV

Run the supplied Colab notebook in order. It validates the 120 input rows, creates analyzed_tickets.csv and .json, presents 10 outputs for manual review, and builds the submission ZIP. CSV entity lists are encoded as JSON strings. These are model predictions, not verified labels.

## Manual review and limitations

Complete manual_review.csv and reflection.txt based on actual model outputs before submitting. No accuracy percentage can be established from the original CSV alone because it has no ground-truth labels. Binary sentiment forces neutral messages into positive or negative. Confidence is a model score, not demonstrated correctness. NER may miss Indian names, brands and places and does not extract every product or issue. The reply prompt discourages fabricated promises but cannot guarantee factual or appropriate replies. All suggested replies require human review.

## Hosting

Create a Hugging Face Docker Space and upload README.md, Dockerfile, requirements.txt, main.py and pipeline_code.py to its repository root. Choose the free CPU hardware if available. Do not upload the dataset or review outputs to a public Space. After build and model startup, use the actual app URL shown by the Space and test `/health`, `/docs`, `/analyze` and `/analyze-batch`. Free Spaces may sleep and need a cold start. Colab is a temporary development environment, not permanent hosting.

## Validation status

The supplied notebook contains live inference and HTTP checks to run in your own Colab session. Creating the notebook does not mean those model runs or the manual review have been completed. Record actual successful tests and deployment URL here before submission.

## References

- https://huggingface.co/docs/transformers/v4.57.1/en/main_classes/pipelines
- https://huggingface.co/google/flan-t5-base
- https://huggingface.co/dslim/bert-base-NER
- https://huggingface.co/distilbert/distilbert-base-uncased-finetuned-sst-2-english
- https://fastapi.tiangolo.com/advanced/events/
- https://huggingface.co/docs/hub/spaces-sdks-docker
- https://research.google.com/colaboratory/faq.html

## Deployed API

https://persevere-mocha-bogus.ngrok-free.dev
