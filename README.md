flowchart TD
    Dev[👨‍💻 Developer] -->|git push| GitHub[🐙 GitHub Repository]

    GitHub --> CI[⚙️ GitHub Actions CI/CD]

    CI --> Test[🧪 Tests & Lint]
    Test --> Security[🔒 Security Scan]
    Security --> Build[🐳 Docker Build]
    Build --> Registry[📦 Docker Registry]

    CI --> Terraform[🌍 Terraform IaC]

    Terraform --> DevEnv[🟢 Dev Environment]
    Terraform --> StageEnv[🟡 Stage Environment]
    Terraform --> ProdEnv[🔴 Prod Environment]

    DevEnv --> FE1[Frontend]
    StageEnv --> FE2[Frontend]
    ProdEnv --> FE3[Frontend]

    FE1 --> API1[Backend API]
    FE2 --> API2[Backend API]
    FE3 --> API3[Backend API]

    API1 --> DB1[(Database)]
    API2 --> DB2[(Database)]
    API3 --> DB3[(Database)]

    ProdEnv --> Monitor[📊 Grafana / Sentry]
