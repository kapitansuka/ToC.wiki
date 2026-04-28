```mermaid
flowchart TD
    %% --- THE PROBLEM TREE (Baseline State) ---
    subgraph ProblemTree [The Problem Tree: Vulnerability & Baseline]
        direction TB
        PR_Macro[Macro/Meso Roots: 98% protection gap, market <br> failure & delayed reactive aid]
        PR_Micro[Micro Roots: 66% have zero savings & <br> rely on climate-sensitive livelihoods]
        
        P_Core((CORE PROBLEM: <br> 20,000 vulnerable households <br> lack financial resilience))
        
        P_Impact[Loss & Damage: Debt traps, malnutrition, <br> school dropouts, & youth exploitation]

        PR_Macro --> P_Core
        PR_Micro --> P_Core
        P_Core --> P_Impact
    end

    %% --- THE INTERVENTION (The Bridge) ---
    subgraph Interventions [The Bridge: Root Project Interventions]
        direction TB
        I1[Financial Subsidy: Deploy $3M to cover <br> $50/yr premiums for 3 years]
        I2[Product Design: Establish Parametric triggers <br> tailored to Typhoons & Floods]
        I3[Community Mobilization: Good Neighbors <br> builds trust and financial literacy]
    end

    %% --- THE SOLUTION TREE (Transformed State) ---
    subgraph SolutionTree [The Solution Tree: Resilience & Outputs]
        direction TB
        S_Output[Direct Outputs: Financial barriers removed <br> & shift to active 'insurance loyalty']
        
        S_Core((CORE OBJECTIVE: <br> 20,000 households enrolled in & protected <br> by a rapid-payout climate insurance ecosystem))
        
        S_Outcome[Immediate Outcomes: Rapid $500 payouts <br> bypass slow institutional aid]
        
        S_Impact[Ultimate Impacts: Debt trap avoided, <br> nutrition maintained, children in school]
        
        S_Goal{ULTIMATE GOAL: <br> Sustained climate resilience and <br> poverty reduction}

        S_Output --> S_Core
        S_Core --> S_Outcome
        S_Outcome --> S_Impact
        S_Impact --> S_Goal
    end

    %% --- NATIONAL ALIGNMENT ---
    subgraph National [Alignment with National Government Priorities]
        direction TB
        NP1[PDP: Expanding financial inclusion. Outcome 1 Climate and disaster risk resilience of communities and institutions increased]
        NP2[NAP: Priority Sectors: Livelihoods, Health and Food Security]
        NP3[NDRRMC: Shift to Anticipatory Action]
        NP4[DSWD: Shock Responsive Social Protection]

    end

    %% --- CAUSAL LINKS ACROSS THE TREES ---
    P_Impact ===>|Triggers the Need For| Interventions
    P_Core -.->|Directly Addressed By| Interventions
    
    I1 --> S_Output
    I2 --> S_Output
    I3 --> S_Output
    
    S_Goal ===> NP1
    S_Goal ===> NP2
    S_Goal ===> NP3

    %% --- STYLING ---
    %% Problem Styling (Reds)
    style P_Core fill:#e74c3c,stroke:#c0392b,stroke-width:3px,color:#fff,text-align:center
    style P_Impact fill:#fdedec,stroke:#e74c3c,stroke-width:2px
    style PR_Macro fill:#fdedec,stroke:#e74c3c,stroke-width:2px
    style PR_Micro fill:#fdedec,stroke:#e74c3c,stroke-width:2px
    style ProblemTree fill:#fdf2f2,stroke:#e74c3c,stroke-width:2px,stroke-dasharray: 5 5

    %% Intervention Styling (Greens)
    style Interventions fill:#eafaf1,stroke:#2ecc71,stroke-width:2px
    style I1 fill:#abebc6,stroke:#2ecc71,stroke-width:2px
    style I2 fill:#abebc6,stroke:#2ecc71,stroke-width:2px
    style I3 fill:#abebc6,stroke:#2ecc71,stroke-width:2px

    %% Solution Styling (Blues & Greens)
    style S_Core fill:#2980b9,stroke:#1f618d,stroke-width:3px,color:#fff,text-align:center
    style S_Output fill:#ebf5fb,stroke:#3498db,stroke-width:2px
    style S_Outcome fill:#ebf5fb,stroke:#3498db,stroke-width:2px
    style S_Impact fill:#ebf5fb,stroke:#3498db,stroke-width:2px
    style S_Goal fill:#27ae60,stroke:#1e8449,stroke-width:3px,color:#fff,text-align:center
    style SolutionTree fill:#f4f9fd,stroke:#2980b9,stroke-width:2px,stroke-dasharray: 5 5

    %% National Alignment Styling (Teals)
    style National fill:#fdfefe,stroke:#34495e,stroke-width:2px,stroke-dasharray: 5 5
    style NP1 fill:#e8f8f5,stroke:#1abc9c,stroke-width:2px
    style NP2 fill:#e8f8f5,stroke:#1abc9c,stroke-width:2px
    style NP3 fill:#e8f8f5,stroke:#1abc9c,stroke-width:2px
    style NP4 fill:#e8f8f5,stroke:#1abc9c,stroke-width:2px

