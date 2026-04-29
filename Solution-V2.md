```mermaid
graph TD
    %% Benefits (The Branches)
    subgraph Benefits [BENEFITS: The Impact]
        B1[Reduced Protection Gap]
        B2[Asset & Livelihood Preservation<br/>Avoiding Predatory Debt]
        B3[Sustained Poverty Graduation]
    end

    %% Main Objective (The Trunk)
    Goal{{"MAIN OBJECTIVE: THE TRUNK<br/>Institutionalized Parametric Insurance<br/>providing rapid liquidity to the ultra-poor"}}

    %% Strategic Means (The Roots)
    subgraph Means [STRATEGIC MEANS: The Roots]
        direction TB

        subgraph Macro_Sol [MACRO: Policy Reform]
            PS1[Streamlined Payout Rules]
            PS2[Procurement Law Reform]
            PS3[Convergence with 4Ps/Social Protection]
        end

        subgraph Meso_Sol [MESO: Market Readiness]
            MS1[High-Res Data Infrastructure]
            MS2[Cooperative Tech Upgrades]
            MS3[Trusted Local Aggregators]
        end

        subgraph Micro_Sol [MICRO: Household Inclusion]
            IS1[Premium Subsidies]
            IS2[Digital Financial Literacy]
            IS3[Integrated National ID/E-Wallets]
        end

        %% Interconnected Bridges
        B_MacroMeso{{Policy-Market Alignment}}
        B_MesoMicro{{Delivery-Trust Link}}
        B_MacroMicro{{Institutional Inclusion}}

        Macro_Sol --- B_MacroMeso --- Meso_Sol
        Meso_Sol --- B_MesoMicro --- Micro_Sol
        Macro_Sol --- B_MacroMicro --- Micro_Sol
    end

    %% Connections
    Means --- Goal
    Goal --- Benefits

    %% Styling
    style Goal fill:#a5d6a7,stroke:#2e7d32,stroke-width:3px
    style Benefits fill:#e8f5e9,stroke:#2e7d32
    style Macro_Sol fill:#e3f2fd,stroke:#1565c0
    style Meso_Sol fill:#f3e5f5,stroke:#7b1fa2
    style Micro_Sol fill:#fffde7,stroke:#fbc02d
    style B_MacroMeso fill:#fff,stroke-dasharray: 5 5
    style B_MesoMicro fill:#fff,stroke-dasharray: 5 5
    style B_MacroMicro fill:#fff,stroke-dasharray: 5 5