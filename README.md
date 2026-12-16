# Credit Score & Loan Approval Dashboard

A full-stack project that brings credit history, monthly loan payments and loan approval predictions into one dashboard. The predictions are educational estimates, not official credit scores or lending decisions.

## Explore the application

| Component | Responsibility | Technologies |
| --- | --- | --- |
| [Dashboard](Cibil_Predictor/Frontend/) | Visualizes credit scores, loan types and monthly payments. Supports printable reports. | React, Vite, Tailwind CSS, Recharts |
| [Application API](Cibil_Predictor/Backend/) | Handles authentication, account data and payment reminders. | Node.js, Express, MongoDB, JWT, Nodemailer |
| [Prediction service](Cibil_Predictor/AIBackend/) | Runs predictions separately from the application API. | Python, Flask, scikit-learn |

## Review the code

```bash
git clone https://github.com/varun615242/Cibil-Predictor.git
cd Cibil-Predictor/Cibil_Predictor
```

See the [project documentation](Cibil_Predictor/README.md) for model details, feature descriptions and development notes. Use synthetic financial data for demonstrations.

[Varun Pothurajula](https://github.com/varun615242) · [Portfolio](https://varun615242.github.io/portfolio/)
