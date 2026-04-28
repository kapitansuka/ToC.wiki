```mermaid
flowchart TD
    %% Household Shock (The Catalyst)
    subgraph Household [Household Level Shock]
        H1[Immediate Annihilation of Livelihood <br> & Zero Financial Buffer]
    end

    %% Negative Coping Mechanisms
    subgraph Coping [Forced Household Coping Mechanisms]
        direction TB
        C1[Drastic Reduction in <br> Daily Consumption/Expenses]
        C2[Desperate Need for <br> Immediate Labor/Income]
        C3[Breakdown of Secure <br> Household Environment]
    end

    %% Direct Child Impacts
    subgraph Child [Immediate Impacts on the Child]
        direction TB
        K1[Health & Nutrition Deficits: <br> Reduced caloric intake, malnutrition, <br> & exposure to waterborne diseases]
        K2[Education Disruption: <br> Pulled out of school due to inability <br> to pay fees or destroyed infrastructure]
        K3[Safeguarding & Protection Risks: <br> Heightened exposure to child labor, <br> exploitation, and unsafe environments]
    end

    %% Core Impact
    subgraph Impact [Ultimate Impact]
        I1((Intergenerational Transfer of Poverty <br> & Severely Compromised Youth Development))
    end

    %% Connections
    Household --> Coping
    H1 --> C1
    H1 --> C2
    H1 --> C3

    Coping --> Child
    C1 --> K1
    C2 --> K2
    C3 --> K3
    C2 --> K3
    
    Child --> Impact
    K1 --> I1
    K2 --> I1
    K3 --> I1

    %% Styling
    style I1 fill:#8e44ad,stroke:#732d91,stroke-width:3px,color:#fff,text-align:center
    style Household fill:#fdedec,stroke:#e74c3c,stroke-width:2px
    style Coping fill:#fef9e7,stroke:#f1c40f,stroke-width:2px
    style Child fill:#e8f4f8,stroke:#3498db,stroke-width:2px