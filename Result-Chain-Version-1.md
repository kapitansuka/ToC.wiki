```mermaid
flowchart BT
    %% --- INPUTS & ACTIVITIES ---
    subgraph Activities [Activities and Inputs]
        direction TB
        A1[Provide $3M premium subsidies <br> for 3 years]
        A2[Design PCI product tailored <br> to Typhoons and Floods]
        A3[Conduct community mobilization and <br> financial literacy programs]
    end

    %% --- OUTPUTS ---
    subgraph Outputs [Outputs - Immediate Deliverables]
        direction TB
        O1[Financial barriers removed for <br> 20,000 vulnerable households]
        O2[Parametric triggers established <br> for rapid $500 payouts]
        O3[Increased community trust and <br> active 'insurance loyalty']
    end

    %% --- OUTCOME ---
    OC((CORE OUTCOME: <br> 20,000 vulnerable households possess <br> financial resilience and protection <br> via the PCI ecosystem))

    %% --- IMPACT ---
    subgraph Impact [Impact - Long-Term Goal]
        direction TB
        IM[Sustained climate resilience: <br> Prevention of debt traps, malnutrition, <br> school dropouts, and youth exploitation]
    end

    %% --- LINKS ---
    A1 --> O1
    A2 --> O2
    A3 --> O3
    
    O1 --> OC
    O2 --> OC
    O3 --> OC
    
    OC --> IM

    %% --- STYLING ---
    style IM fill:#27ae60,stroke:#1e8449,stroke-width:3px,color:#fff,text-align:center
    style OC fill:#2980b9,stroke:#1f618d,stroke-width:3px,color:#fff,text-align:center
    style Outputs fill:#ebf5fb,stroke:#3498db,stroke-width:2px
    style Activities fill:#eafaf1,stroke:#2ecc71,stroke-width:2px
