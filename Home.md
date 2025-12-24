```mermaid
graph TD
    %% Define Styles
    classDef storage fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef process fill:#fff3e0,stroke:#e65100,stroke-width:2px,stroke-dasharray: 5 5;
    classDef firewall fill:#ffebee,stroke:#b71c1c,stroke-width:2px;

    %% Nodes
    Source[("Source Systems<br/>(ERP, CRM, Excel)")]:::storage
    
    subgraph "ETL: Extraction"
        LSET_CET["Get LSET & CET<br/>(Incremental Extract)"]:::process
    end

    Stage[("Staging Area<br/>(Raw Data)")]:::storage
    
    subgraph "Data Quality Firewall"
        DQ_Check{{"Check DQ Rules"}}:::firewall
        Error_Log[("Audit/Error Log")]:::storage
    end

    NDS[("NDS (Normalized Data Store)<br/>Model: 3NF")]:::storage
    
    subgraph "ETL: Loading DDS"
        Dim_Fact_Load["Transform to<br/>Star Schema"]:::process
        SCD_Check["Handle SCD<br/>(Type 1, 2, 3)"]:::process
    end

    DDS[("DDS (Dimensional Data Store)<br/>Data Warehouse/Mart")]:::storage
    
    OLAP["OLAP Cubes<br/>(Pre-aggregated)"]:::storage
    
    BI_Apps["BI Applications<br/>(Power BI, Tableau)"]:::storage

    %% Connections
    Source --> LSET_CET
    LSET_CET -->|"Extract Delta (LSET < Updated <= CET)"| Stage
    
    Stage --> DQ_Check
    DQ_Check -->|"Pass (Valid Data)"| NDS
    DQ_Check -->|"Fail (Bad Data)"| Error_Log
    
    NDS --> Dim_Fact_Load
    Dim_Fact_Load --> SCD_Check
    SCD_Check --> DDS
    
    DDS --> OLAP
    DDS --> BI_Apps
    OLAP --> BI_Apps
```