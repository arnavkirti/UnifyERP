# UnifyERP

UnifyERP is an ERP integration middleware that maps invoice and job data from multiple ERP systems—such as SAP, Oracle, and Microsoft Dynamics—into one standardized JSON schema.

It provides a single API layer for downstream applications, reducing the need to build and maintain separate integrations for every ERP source.

**Live demo:** https://unify-erp.vercel.app/

## Screenshot

![UnifyERP home page](https://github.com/user-attachments/assets/90628941-f414-45bb-8fa4-b40b22e53e6a)

## The problem

Enterprise teams often need to integrate with several ERP systems. Each system uses different field names, data formats, authentication methods, and API conventions.

UnifyERP normalizes ERP-specific invoice and job data into a common schema, so consuming applications can work with one predictable data model.

```text
SAP ────────┐
            ├──> UnifyERP transformation layer ──> Standardized JSON API
Oracle ─────┤
            │
Dynamics ───┘
```

## Features

- Standardized JSON schema for ERP invoice and job data
- ERP-specific mapping configurations for SAP, Oracle, and Microsoft Dynamics
- API layer that accepts ERP data and returns normalized output
- Sample input and output files for testing integrations
- Documentation generator based on mapping definitions
- Frontend dashboard for exploring the integration workflow

## What is implemented

| Capability | Status |
|---|---|
| Unified JSON schema | Implemented |
| SAP, Oracle, and Dynamics sample mappings | Implemented |
| Data transformation scripts | Implemented |
| API service | Implemented |
| Frontend dashboard | Implemented |
| OAuth 2.0 authentication | Prototype / verify implementation |
| AI compatibility assessment | Prototype / planned |
| Predictive integration analytics | Prototype / planned |
| Automatic schema-change adaptation | Planned |

Update the status column to match the actual implementation before publishing.

## Tech stack

| Layer | Technologies |
|---|---|
| JavaScript backend | Node.js, Express.js |
| Python backend | Python |
| Frontend | JavaScript, HTML, CSS |
| Data modeling | JSON Schema |
| Security | OAuth 2.0, token-based authentication |
| Automation | Shell scripts |
| AI / analytics | Machine learning prototypes |

## Project structure

```text
.
├── backend/          # JavaScript/Node.js API service
├── backend_py/       # Python backend or transformation utilities
├── frontend/         # Web dashboard
├── samples/          # Example SAP, Oracle, and Dynamics input data
├── mappings/         # ERP-specific mapping definitions
├── transformer/      # Data transformation logic
├── output/           # Standardized transformed output
├── docs/             # Generated API documentation
├── standardized_schema.json
└── README.md
```

## Quickstart

### 1. Clone the repository

```bash
git clone https://github.com/arnavkirti/UnifyERP.git
cd UnifyERP
```

### 2. Run the JavaScript backend

```bash
cd backend
npm install
npm start
```

The API should be available at:

```text
http://localhost:3000
```

### 3. Run the Python backend

If you are using the Python service or transformation utilities:

```bash
cd ../backend_py
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

### 4. Run the frontend

```bash
cd ../frontend
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

## API usage

### Transform ERP data

Send an ERP-specific invoice or job payload to the transformation endpoint:

```bash
curl -X POST http://localhost:3000/api/transform \
  -H "Content-Type: application/json" \
  -d @samples/sap_invoice.json
```

Example response:

```json
{
  "invoice_id": "INV-001",
  "vendor": "Acme Corp",
  "amount": 1250.5,
  "currency": "USD",
  "status": "pending",
  "source_system": "SAP"
}
```

Replace the endpoint, sample filename, and response fields with the values implemented in the backend.

## Unified schema

The standardized schema is defined in `standardized_schema.json`.

A normalized invoice record includes fields such as:

| Field | Description |
|---|---|
| `invoice_id` | Unique invoice identifier |
| `vendor` | Supplier or vendor name |
| `amount` | Invoice amount |
| `currency` | Currency code |
| `status` | Invoice processing status |
| `source_system` | Source ERP system |
| `created_at` | Record creation timestamp |

Add the complete schema or link directly to `standardized_schema.json`.

## Example transformation

```text
SAP input:
{
  "BELNR": "INV-001",
  "LIFNR": "Acme Corp",
  "WRBTR": "1250.50",
  "WAERS": "USD"
}

Standardized output:
{
  "invoice_id": "INV-001",
  "vendor": "Acme Corp",
  "amount": 1250.50,
  "currency": "USD",
  "source_system": "SAP"
}
```

## Security

- Use HTTPS in production.
- Store OAuth credentials, API keys, and secrets in environment variables or a secret manager.
- Do not commit `.env` files, private keys, or credentials.
- Validate all incoming ERP payloads before transformation.
- Apply role-based access control for administrative operations.
- Rate-limit public API endpoints.

## Documentation

The documentation generator creates API documentation from mapping definitions.

To regenerate documentation:

```bash
cd doc-generator
# Add the actual command here
```

Generated documentation includes:

- Input and output schema definitions
- API endpoint specifications
- ERP-specific examples
- Mapping version history

## Demo

The deployed frontend is available at:

https://unify-erp.vercel.app/

Use the demo to explore the ERP integration interface. For API testing, run the backend locally and use the sample files in `samples/`.

## Roadmap

- [ ] Add more ERP connectors
- [ ] Add automated integration tests
- [ ] Publish OpenAPI/Swagger documentation
- [ ] Add authentication flows for SAP and Oracle
- [ ] Add real-time synchronization
- [ ] Improve AI-based compatibility assessment
- [ ] Add performance benchmarks

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Open a pull request with a clear explanation

## Authors

Built by [Arnav Kirti](https://github.com/arnavkirti) and [Harshit Kumar](https://github.com/harshitk04).
