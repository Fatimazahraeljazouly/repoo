```mermaid
flowchart TD
  A[Agent App]
  B[API classify - FastAPI]
  C[CLIP ONNX Encoder]
  D[ONNX Heads - Runtime]
  E[Prediction]
  F[Review JSON File]
  G[Training Pipeline - Python]
  H[classsss Templates V1]
  I[Train Candidate - PyTorch]
  J[Track Run - MLflow]
  K{Evaluation}
  L[Deploy to out]
  M[Keep current model]
  N[Schedule - Windows Task Scheduler]

  A --> B
  B --> C
  C --> D
  D --> E
  E --> F
  N --> G
  F --> G
  H --> G
  G --> I
  I --> J
  I --> K
  K -->|Pass| L
  K -->|Fail| M
  L --> B
```
