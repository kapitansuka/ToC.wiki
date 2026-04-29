### Problem Tree Visualization

```mermaid
graph TD
    %% Consequences (The Branches)
    subgraph Branches [CONSEQUENCES: The Impact]
        C1[98% Protection Gap]
        C2[Asset Liquidation & Debt]
        C3[Entrenched Poverty Cycle]
    end

    %% Core Problem (The Trunk)
    Core{{"CORE PROBLEM<br/>The ultra-poor are systematically excluded from<br/>rapid financial safety nets like parametric insurance"}}

    %% Interconnected Roots (The Base)
    subgraph Roots [ROOT CAUSES: Structural Barriers]
        direction TB

        subgraph Macro [MACRO: Policy & Governance]
            P1[Admin Bottlenecks]
            P2[Procurement Law RA 9184]
            P3[Siloed Social Programs]
        end

        subgraph Meso [MESO: Markets & Institutions]
            S1[High Basis Risk]
            S2[Market Setup Costs]
            S3[Capacity Gaps]
        end

        subgraph Micro [MICRO: Households]
            M1[Severe Affordability]
            M2[Digital Divide]
            M3[Low Trust/Literacy]
        end

        %% Interconnected Bridges (The Connective Tissue)
        Bridge1{{Macro-Meso Bridge}}
        Bridge2{{Meso-Micro Bridge}}
        Bridge3{{Macro-Micro Bridge}}

        %% Connections between Levels
        Macro --- Bridge1 --- Meso
        Meso --- Bridge2 --- Micro
        Macro --- Bridge3 --- Micro
    end

    %% Main Flow
    Roots --- Core
    Core --- Branches

    %% Styling
    style Core fill:#f96,stroke:#333,stroke-width:3px
    style Branches fill:#e1f5fe,stroke:#01579b
    style Macro fill:#fff3e0,stroke:#e65100
    style Meso fill:#f3e5f5,stroke:#4a148c
    style Micro fill:#f1f8e9,stroke:#1b5e20
    style Bridge1 fill:#fff,stroke-dasharray: 5 5
    style Bridge2 fill:#fff,stroke-dasharray: 5 5
    style Bridge3 fill:#fff,stroke-dasharray: 5 5