# MedSAM2 + MedSAM3 Inference Server for Colab

A pair of Google Colab notebooks for deploying `MedSAM2` and `MedSAM3` as public inference servers using:

- `FastAPI`
- `ngrok`
- optional bearer-token auth
- Colab `T4 GPU`

This repo is intended for practical deployment and testing, not just notebook experimentation.

## What This Repo Contains

- [medsam2-server.ipynb](./medsam2-server.ipynb)
  - deploys MedSAM2 as a FastAPI server
  - best for `box` or `point` prompted segmentation

- [medsam3-server.ipynb](./medsam3-server.ipynb)
  - deploys MedSAM3 as a FastAPI server
  - best for `text-guided` segmentation

## Why Two Server Notebooks

`MedSAM2` and `MedSAM3` do not use the same prompt style, so they should not share one identical inference interface.

### MedSAM2

MedSAM2 is `spatially prompted`.

That means requests should provide either:

- `box`
- or `point_coords` plus optional `point_labels`

### MedSAM3

MedSAM3 is `text-guided`.

That means requests should provide:

- a short lesion prompt such as `brain lesion` or `brain tumor`
- optionally an `roi_box` to constrain segmentation

## What You Get

Both notebooks provide:

- local FastAPI server in Colab
- optional public URL via ngrok
- `/docs` Swagger UI
- `GET /healthz`
- `GET /v1/models`
- an `OpenAI-style` endpoint at `/v1/responses`
- a direct segmentation endpoint

## Endpoints

### MedSAM2 notebook

- `GET /healthz`
- `GET /v1/models`
- `POST /v1/segmentations`
- `POST /v1/segmentations/upload`
- `POST /v1/responses`

### MedSAM3 notebook

- `GET /healthz`
- `GET /v1/models`
- `POST /v1/segmentations`
- `POST /v1/segmentations/upload`
- `POST /v1/responses`

## Colab Secrets

Both notebooks support optional Colab secrets.

### For MedSAM2

- `HF_TOKEN`
- `NGROK_AUTHTOKEN`
- `MEDSAM2_API_KEY`

### For MedSAM3

- `HF_TOKEN`
- `NGROK_AUTHTOKEN`
- `MEDSAM3_API_KEY`

## Behavior When Secrets Are Missing

### No API key

- the server still runs
- bearer auth is disabled for that session

### No ngrok authtoken

- FastAPI still runs locally inside Colab
- no public tunnel is created

### No HF token

- downloads still try anonymously
- MedSAM2 usually still works because its main checkpoint is public
- MedSAM3 may still require Hugging Face gated access depending on the SAM3 asset path

## Recommended Colab Runtime

- `Hardware accelerator`: `T4 GPU`
- standard Colab Python runtime

## T4 Notes

### MedSAM2 on T4

- generally easier to run
- simpler deployment path
- box/point prompting is usually more stable

### MedSAM3 on T4

- supported in the working notebook
- more complex setup
- needed extra compatibility handling
- text-guided segmentation is more flexible but also more sensitive

## Typical Workflow

### For MedSAM2

1. Open [medsam2-server.ipynb](./medsam2-server.ipynb) in Colab.
2. Set runtime to `T4 GPU`.
3. Add optional secrets.
4. Run cells in order.
5. Wait for the notebook to print:
   - local URL
   - or public ngrok URL
   - docs URL
6. Send requests with:
   - `box`
   - or `point_coords`

### For MedSAM3

1. Open [medsam3-server.ipynb](./medsam3-server.ipynb) in Colab.
2. Set runtime to `T4 GPU`.
3. Add optional secrets.
4. Make sure Hugging Face access is valid if the SAM3 assets are gated.
5. Run cells in order.
6. Wait for the notebook to print:
   - local URL
   - or public ngrok URL
   - docs URL
7. Send requests with:
   - `prompt`
   - optional `roi_box`

## Request Styles

### Direct REST

Each notebook exposes a direct segmentation endpoint.

This is the recommended production-style path.

### OpenAI-style

Each notebook also exposes `/v1/responses`.

This endpoint is designed to feel familiar to OpenAI-style clients, but it is not a full byte-for-byte implementation of the OpenAI API.

Important:

- in `MedSAM2`, you still must pass spatial prompts at the top level
- in `MedSAM3`, you still must pass a segmentation prompt and optional ROI controls

## Example Use Cases

Use the MedSAM2 server when:

- you already know approximately where the lesion is
- you want more stable lesion-focused segmentation
- your workflow naturally produces boxes or points

Use the MedSAM3 server when:

- you want text-guided segmentation
- you want concept-driven prompts like `brain lesion`
- you want a more flexible but more experimental setup

## Repo Structure

```text
.
|-- medsam2-server.ipynb
|-- medsam3-server.ipynb
|-- README.md
`-- .gitignore
```

## Intended Use

This repository is for:

- research
- prototyping
- educational demos
- inference server deployment experiments

It is not intended for:

- clinical diagnosis
- treatment decisions
- unsupervised medical use

## Disclaimer

This project is provided for research and educational purposes only. It does not provide medical advice, diagnosis, or treatment.
