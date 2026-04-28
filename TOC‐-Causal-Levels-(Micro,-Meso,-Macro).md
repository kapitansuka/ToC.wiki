```mermaid
flowchart TD
    %% MACRO LEVEL (Top Tier)
    subgraph Macro [Macro Level: Policy, Markets & Governance]
        direction TB
        M1[Market Failure: <br> Commercial insurers lack localized data <br> and profit incentives for the rural poor]
        M2[Institutional Paradigm: <br> National disaster response is fundamentally <br> reactive, not anticipatory]
        M3[Policy Gap: <br> Lack of national frameworks for subsidized <br> climate risk transfer at the base of the pyramid]
    end

    %% MESO LEVEL (Middle Tier)
    subgraph Meso [Meso Level: Programmatic & Systemic Delivery]
        direction TB
        S1[Systemic Gap: <br> A 98% catastrophe protection gap <br> leaves communities financially exposed]
        S2[Delivery Bottleneck: <br> Centralized finance lacks trusted, 'last-mile' <br> distribution channels]
        S3[The Recovery Deficit: <br> LGU and institutional aid delivery <br> is critically delayed by weeks or months]
    end

    %% MICRO LEVEL (Bottom Tier)
    subgraph Micro [Micro Level: Community & Household Dynamics]
        direction TB
        C1[Baseline Vulnerability: <br> Zero household savings & reliance <br> on climate-sensitive livelihoods]
        C2[Behavioral Reality: <br> Distrust of formal finance & fatalistic <br> normalization of disaster risk]
        C3[Negative Coping: <br> Forced reliance on predatory loan sharks <br> & severe cuts to food/education]
        
        %% Ultimate Impact
        C4((CORE IMPACT: <br> The Inescapable Climate-Poverty Cycle <br> and Permanent Loss & Damage))
    end

    %% Causal Linkages (Macro to Meso)
    M1 --> S1
    M3 --> S1
    M1 --> S2
    M2 --> S3

    %% Causal Linkages (Meso to Micro)
    S1 --> C2
    S2 --> C2
    S1 --> C3
    S3 --> C3

    %% Causal Linkages (Within Micro)
    C1 --> C2
    C1 --> C3
    C2 --> C3
    C3 --> C4

    %% Styling
    style C4 fill:#e74c3c,stroke:#c0392b,stroke-width:3px,color:#fff,text-align:center
    style Macro fill:#e8f4f8,stroke:#3498db,stroke-width:2px
    style Meso fill:#fef9e7,stroke:#f1c40f,stroke-width:2px
    style Micro fill:#fdedec,stroke:#e74c3c,stroke-width:2px