# MaxME User Journey Flowchart

```mermaid
graph TD
    %% Styles
    classDef stage fill:#e1f5fe,stroke:#01579b,stroke-width:2px,rx:10,ry:10;
    classDef decision fill:#fff9c4,stroke:#fbc02d,stroke-width:2px,rx:5,ry:5;
    classDef process fill:#f3e5f5,stroke:#7b1fa2,stroke-width:1px,rx:5,ry:5;
    classDef terminator fill:#ffebee,stroke:#c62828,stroke-width:2px,rx:20,ry:20;
    classDef triage fill:#e0f2f1,stroke:#00695c,stroke-width:2px,stroke-dasharray: 5 5;

    Start([User Enters System]) --> UniversalOpening[Universal Opening Template<br/>Triple A: Acceptance & Affirmation]
    UniversalOpening --> Stage1_DREAM

    %% STAGE 1: DREAM
    subgraph Stage1_DREAM [Stage 1: DREAM Model]
        direction TB
        S1_Intro[Intro: Explore Desire & Readiness]
        S1_Prompts[Reflective Prompts: D-R-E-A-M<br/>Define, Rate, Evaluate, Acknowledge, Match]
        S1_Check{Readiness Score > 3?}
        
        S1_Intro --> S1_Prompts
        S1_Prompts --> S1_Check
        S1_Check -- No --> S1_ROO[Micro-Intervention Loop: ROO<br/>Reality, Options, Obstacles, Ownership]
        S1_ROO --> S1_Check
    end

    S1_Check -- Yes --> S1_Adapt[Universal Adaptation Loop<br/>Refine Initial Goal?]
    S1_Adapt --> Stage2_CALM

    %% STAGE 2: CALM
    subgraph Stage2_CALM [Stage 2: CALM Model]
        direction TB
        S2_Intro[Intro: Psychological Safety & Context]
        S2_Prompts[Reflective Prompts: C-A-R-E<br/>Context, Analysis, Long-Term, Measure]
        S2_TraumaCheck[Trauma Check: Indirect & Gentle]
        
        S2_Intro --> S2_Prompts
        S2_Prompts --> S2_TraumaCheck
    end

    S2_TraumaCheck --> Triage1

    %% TRIAGE DASHBOARD 1
    subgraph Triage1 [Triage Dashboard 1]
        direction TB
        T1_Check{Assessment}
        T1_Referral[Human Referral Protocol<br/>Flashbacks, Self-Harm, EAS >= 8]
        T1_Trauma[Branch to TRAUMA Model<br/>Significant Trauma, EAS 6-7]
        T1_Proceed[Proceed to RHYTHM<br/>Regulated, EAS <= 5]
        
        T1_Check -- Critical --> T1_Referral
        T1_Check -- High Risk --> T1_Trauma
        T1_Check -- Safe --> T1_Proceed
    end
    
    T1_Referral --> End_Referral([End: Referral to Specialist])
    T1_Trauma --> Stage3_TRAUMA

    %% STAGE 3: TRAUMA (Conditional)
    subgraph Stage3_TRAUMA [Stage 3: TRAUMA Model]
        direction TB
        S3_Intro[Intro: Stabilisation Focus]
        S3_Prompts[Reflective Prompts: T-R-A-U-M-A<br/>Trigger, Relational, Awareness, Uncover, Meaning, Action]
        S3_PostCheck{EAS Check}
        
        S3_Intro --> S3_Prompts
        S3_Prompts --> S3_PostCheck
        S3_PostCheck -- EAS >= 6 & Reframe --> S3_Proceed[Proceed]
        S3_PostCheck -- EAS <= 5 or Dysregulated --> S3_Refer[Refer to Practitioner]
    end

    S3_Proceed --> Stage4_RHYTHM
    S3_Refer --> End_Referral
    T1_Proceed --> Stage4_RHYTHM

    %% STAGE 4: RHYTHM
    subgraph Stage4_RHYTHM [Stage 4: RHYTHM Model]
        direction TB
        S4_Intro[Intro: Bio-Psycho-Social Audit]
        S4_Prompts[Reflective Prompts: R-H-Y-T-H-M<br/>Readiness, Habits, Yield, Tone, Harmony, Motivation]
        S4_CareCheck{Caring Role Strain?}
        
        S4_Intro --> S4_Prompts
        S4_Prompts --> S4_CareCheck
    end

    S4_CareCheck -- Yes (CLI >= 7) --> Stage5_CARE
    S4_CareCheck -- No (CLI <= 6) --> Stage6_VALUE

    %% STAGE 5: CARE (Conditional)
    subgraph Stage5_CARE [Stage 5: CARE Model]
        direction TB
        S5_Intro[Intro: Caregiver Restoration]
        S5_Prompts[Reflective Prompts: C-A-R-E<br/>Capacity, Attachment, Resilience, Empowerment]
        S5_Check[Capacity Restored?]
        
        S5_Intro --> S5_Prompts
        S5_Prompts --> S5_Check
    end

    S5_Check --> Stage6_VALUE

    %% STAGE 6: VALUE
    subgraph Stage6_VALUE [Stage 6: VALUE Model]
        direction TB
        S6_Gate[Value Comprehension Gate]
        S6_Intro[Intro: I AM Integration]
        S6_Prompts[Reflective Prompts: V-A-L-U-E<br/>Visualise, Acknowledge, Live, Understand, Evolve]
        S6_Synthesis[I AM Synthesis]
        
        S6_Gate --> S6_Intro
        S6_Intro --> S6_Prompts
        S6_Prompts --> S6_Synthesis
    end

    S6_Synthesis --> Stage7_MONEY

    %% STAGE 7: MONEY
    subgraph Stage7_MONEY [Stage 7: MONEY Model]
        direction TB
        S7_Intro[Intro: Financial Self-Regulation]
        S7_Prompts[Reflective Prompts: M-O-N-E-Y<br/>Mindset, Organisation, Needs, Empowerment, Yoke]
        S7_Plan[Financial Alignment Plan]
        
        S7_Intro --> S7_Prompts
        S7_Prompts --> S7_Plan
    end

    S7_Plan --> Stage8_ALIGN

    %% STAGE 8: ALIGN
    subgraph Stage8_ALIGN [Stage 8: ALIGN Model]
        direction TB
        S8_Intro[Intro: Adaptive Learning Mastery]
        S8_Scale[Step 1: Category Scaling<br/>Career, Skills, Wellbeing]
        S8_Triage[Step 2: Algorithmic Triage & Validation]
        S8_Vision[Final Validation: 6-Month Vision]
        S8_Assign[Step 3: Model Assignment]
        
        S8_Intro --> S8_Scale
        S8_Scale --> S8_Triage
        S8_Triage --> S8_Vision
        S8_Vision --> S8_Assign
    end

    S8_Assign --> FinalOutput[Final AI Output & Transition]
    FinalOutput --> End_Development([End: Begin Development Phase])

    %% Global Loops
    SystemicLoop[Systemic Feedback Loop<br/>Return to CALM if Dysregulated] -.-> Stage2_CALM

    %% Styling Application
    class Stage1_DREAM,Stage2_CALM,Stage3_TRAUMA,Stage4_RHYTHM,Stage5_CARE,Stage6_VALUE,Stage7_MONEY,Stage8_ALIGN stage;
    class S1_Check,S3_PostCheck,S4_CareCheck,T1_Check decision;
    class Start,End_Referral,End_Development terminator;
    class Triage1 triage;

```
