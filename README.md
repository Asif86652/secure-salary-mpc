# Secure Salary Average using MPC

A classroom prototype for three-party salary aggregation using Shamir Secret Sharing, ECDH, ECDSA, HKDF, and AES-GCM.

## Run locally

    python -m venv .venv
    # Windows: .venv\\Scripts\\activate
    # macOS/Linux: source .venv/bin/activate
    pip install -r requirements.txt
    streamlit run app.py

## REST API

Start in a second terminal:

    uvicorn api:app --reload

- Health: GET /health
- Protocol information: GET /v1/info
- Classroom aggregate demo: POST /v1/demo/aggregate
- Interactive docs: /docs

Example JSON body: {"participant_salaries": [85000, 92000, 105000]}

PRIVACY WARNING: the demo API receives all three salaries in one HTTP request and runs all participants in one process. It is not genuinely distributed MPC and must not receive real confidential salary data. The existing Streamlit UI has the same limitation. The API demonstrates backend integration only.

## Security demonstrations

    python attacks/demo_attacks.py

## Benchmark

    python benchmark.py --iterations 25

Reports min, mean, median, p95, and max local end-to-end latency. Not a network or multi-machine benchmark.

## Tests

    pytest -q

## Deployment

The existing Streamlit app can continue on Streamlit Community Cloud. render.yaml describes a separate FastAPI service on Render. Deploy it as a Blueprint from this repository.

## Documentation
- docs/threat_model.md
- docs/key_lifecycle.md
- docs/architecture.md
- docs/security_evaluation.md

## Limitations
- All three participants are simulated in one Python process.
- API demo accepts all three plaintext inputs centrally.
- Signing keys are generated in-process; there is no real identity enrollment or revocation authority.
- Threshold is three-of-three, so one unavailable participant prevents reconstruction.
- No malicious-secure MPC, verifiable secret sharing, or Byzantine fault tolerance is implemented.
- No formal side-channel assessment has been performed.

Do not use this educational prototype for production salary data without independent security review and a genuinely distributed participant architecture.
