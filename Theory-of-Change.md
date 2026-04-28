```mermaid
flowchart BT
    %% 1. THE ROOT SOLUTIONS (Inputs/Interventions)
    subgraph Interventions [Root Solutions: Project Interventions]
        direction TB
        I1[Financial Subsidy: Deploy $3M to cover <br> $50/yr premiums for 3 years]
        I2[Product Design: Establish Parametric triggers <br> tailored to Typhoons & Floods]
        I3[Community Mobilization: Good Neighbors <br> builds trust and financial literacy]
    end

    %% 2. THE OUTPUTS (Systemic & Behavioral Fixes)
    subgraph Outputs [Direct Outputs: Systemic & Behavioral Shifts]
        direction TB
        O1[Financial barrier removed for <br> extreme-poor households]
        O2[Shift from fatalism to active <br> 'insurance loyalty' & financial agency]
    end

    %% 3. THE CORE OBJECTIVE
    CO((CORE OBJECTIVE: <br> 20,000 vulnerable households are <br> enrolled in and protected by a <br> rapid-payout climate insurance ecosystem))

    %% 4. IMMEDIATE OUTCOMES (Shock Response)
    subgraph Outcomes [Immediate Outcomes: The Shock Response]
        direction TB
        R1[Automated, unconditional cash payouts <br> up to $500 disbursed within days]
        R2[Elimination of the 'Recovery Deficit' <br> and bypass of slow institutional aid]
    end

    %% 5. ULTIMATE IMPACTS (Resilience)
    subgraph Impacts [Ultimate Impacts: Child & Economic Resilience]
        direction TB
        E1[Economic: Debt trap avoided; no reliance <br> on predatory loan sharks]
        E2[Human Capital: Daily nutrition maintained <br> and children kept in school]
        E3[Safeguarding: Household stability prevents <br> youth exploitation and hazardous labor]
    end

    %% 6. ULTIMATE GOAL
    UG{ULTIMATE GOAL: <br> Sustained climate resilience and <br> poverty reduction despite <br> escalating climate hazards}

    %% 7. NATIONAL PRIORITIES (Macro Alignment)
    subgraph National [Alignment with National Government Priorities]
        direction TB
        NP1[Philippine Development Plan <br> Expanding financial inclusion & <br> reducing the 98% protection gap]
        NP2[National Climate Change Action Plan <br> Ensuring human security, food security, <br> & local adaptive capacity]
        NP3[NDRRMC & Anticipatory Action Bill <br> Institutionalizing pre-disaster financial <br> mechanisms over reactive relief]
    end

    %% CAUSAL LINKS (Bottom-Up)
    I1 --> O1
    I3 --> O2
    I2 --> CO
    
    O1 --> CO
    O2 --> CO
    
    CO --> R1
    CO --> R2
    
    R1 --> E1
    R1 --> E2
    R1 --> E3
    R2 --> E1
    
    E1 --> UG
    E2 --> UG
    E3 --> UG

    %% Links to National Priorities
    UG --> NP1
    UG --> NP2
    UG --> NP3

    %% STYLING FOR GITHUB (Positive / Growth Colors)
    style UG fill:#27ae60,stroke:#1e8449,stroke-width:3px,color:#fff,text-align:center
    style CO fill:#2980b9,stroke:#1f618d,stroke-width:3px,color:#fff,text-align:center
    style Interventions fill:#eafaf1,stroke:#2ecc71,stroke-width:2px
    style Outputs fill:#ebf5fb,stroke:#3498db,stroke-width:2px
    style Outcomes fill:#fef9e7,stroke:#f1c40f,stroke-width:2px
    style Impacts fill:#f4ecf7,stroke:#9b59b6,stroke-width:2px
    style National fill:#fdfefe,stroke:#34495e,stroke-width:2px,stroke-dasharray: 5 5
    style NP1 fill:#e8f8f5,stroke:#1abc9c,stroke-width:2px
    style NP2 fill:#e8f8f5,stroke:#1abc9c,stroke-width:2px
    style NP3 fill:#e8f8f5,stroke:#1abc9c,stroke-width:2px
