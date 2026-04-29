### Problem Tree Visualization

```mermaid
graph TD
    %% Consequences (The Branches)
    subgraph Consequences [CONSEQUENCES: The Branches]
        C1[98% Protection Gap]
        C2[Destructive Coping Mechanisms<br>Asset Selling & Predatory Loans]
        C3[Entrenched Poverty Cycle]
    end

    %% Core Problem (The Trunk)
    Core{{"CORE PROBLEM: THE TRUNK<br/>Systemic exclusion of the ultra-poor from<br/>rapid parametric insurance safety nets"}}

    %% Root Causes (The Roots)
    subgraph Roots [ROOT CAUSES: The Roots]
        direction TB
        
        subgraph Micro [MICRO: Individuals]
            M1[Severe Affordability<br/>Subsistence living]
            M2[Low Literacy & Trust<br/>Trigger misunderstanding]
            M3[Documentation Deficit<br/>No formal IDs/Titles]
            M4[Digital Divide<br/>e-Wallet navigation]
        end

        subgraph Meso [MESO: Markets]
            S1[Capacity Gap<br/>Rural bank technical lag]
            S2[Basis Risk<br/>Payout/Damage mismatch]
            S3[High Setup Costs<br/>Data & Modeling]
            S4[Last-Mile Barriers<br/>Lack of intermediaries]
        end

        subgraph Macro [MACRO: Policy]
            P1[Admin Bottlenecks<br/>Vague JMC rules]
            P2[Procurement Laws<br/>RA 9184 restrictions]
            P3[Policy Silos<br/>Siloed 4Ps vs. DRF]
        end
    end

    %% Connections
    Micro --- Roots
    Meso --- Roots
    Macro --- Roots
    Roots --- Core
    Core --- Consequences

    %% Styling
    style Core fill:#f96,stroke:#333,stroke-width:4px
    style Consequences fill:#d4edda,stroke:#28a745
    style Roots fill:#fff3cd,stroke:#ffc107