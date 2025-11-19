# MaxME Diagnostic Pipeline: User Scenario Walkthrough

This document illustrates the MaxME Integrated Diagnostic Engine in action through a concrete user scenario. It demonstrates the flow, logic, and adaptive nature of the system as defined in the `flow.txt` and `user_flow.md` specifications.

## Persona Profile
**Name:** Sarah
**Age:** 34
**Role:** Marketing Director
**Context:** High achiever, mother of two young children (3 and 5).
**Presenting Issue:** Feeling "burnt out," questioning if she's in the right career, feeling constantly overwhelmed by juggling work and home life.
**Emotional State:** Anxious, tired, but functionally stable.

---

## Pipeline Walkthrough

### 1. System Entry & Universal Opening
**System Logic:** `Start` -> `UniversalOpening`
**AI:** "Welcome. This journey is about understanding where you are right now and what you truly desire to move towards... To begin, what is the change or achievement you feel most drawn to explore in your life or work right now?"

### 2. Stage 1: DREAM Model (Desire & Readiness)
**System Logic:** `Stage1_DREAM` -> `S1_Check`
**Sarah:** "I want to find a way to work that doesn't leave me exhausted every day. Maybe I need a new job, or maybe I just need to quit."
**AI (Reflective Prompt - D):** "You desire a work life that sustains rather than drains you. Why does this matter to you, now?"
**Sarah:** "Because I'm snapping at my kids and I feel like I'm losing myself."
**AI (Reflective Prompt - R):** "On a scale of 1-10, how ready do you feel to take steps toward this change?"
**Sarah:** "Honestly? A 3. I'm terrified of losing the income."

**System Logic:** `Readiness Score <= 3` -> `S1_ROO` (Micro-Intervention Loop)
**AI (ROO - Reality):** "It's completely understandable to feel stuck. Let's look at the Reality: You need energy, but you also need security. What are the Options, no matter how small?"
**Sarah:** "I could reduce my hours? Or maybe delegate more?"
**AI (ROO - Ownership):** "Given that, what is one tiny step you feel accountable to take?"
**Sarah:** "I can talk to my boss about a 4-day week."
**AI:** "That is a powerful step." -> **Readiness re-evaluated to 5.**

**System Logic:** `S1_Adapt` (Universal Adaptation Loop)
**AI:** "Does this refine your initial goal?"
**Sarah:** "Yes, it's not necessarily about quitting, it's about *boundaries*."

### 3. Stage 2: CALM Model (Safety & Context)
**System Logic:** `Stage2_CALM` -> `Triage1`
**AI:** "Let's understand the emotional landscape. What is the dominant feeling you're carrying?"
**Sarah:** "Overwhelm. Just constant noise."
**AI (Trauma Check):** "Do you notice any strong emotional responses tied to the past?"
**Sarah:** "No, it's just the present pressure."

**System Logic:** `Triage1` -> `T1_Check`
*   **Assessment:** Emotional Activation Score (EAS) is ~4 (Regulated enough). No trauma indicators.
*   **Decision:** Proceed to RHYTHM.

### 4. Stage 3: TRAUMA Model
**System Logic:** *SKIPPED* (User is safe).

### 5. Stage 4: RHYTHM Model (Bio-Psycho-Social Audit)
**System Logic:** `Stage4_RHYTHM` -> `S4_CareCheck`
**AI:** "If your daily energy were a battery, what percentage would it be?"
**Sarah:** "About 20%."
**AI (Reflective Prompt - R):** "What does your body most need?"
**Sarah:** "Sleep. Uninterrupted sleep."
**AI (Caring Responsibilities Check):** "Do you dedicate significant energy to caring responsibilities?"
**Sarah:** "Yes, my two kids. It's non-stop."
**AI:** "On a scale of 0-10, how much strain does this place on you?"
**Sarah:** "Right now? An 8."

**System Logic:** `Caring Load Index (CLI) >= 7` -> `Stage5_CARE` (Branching)
**AI:** "The strain you're under is significant. The system suggests we pause and use the CARE model to restore your energy first. Does that feel supportive?"
**Sarah:** "Yes, please."

### 6. Stage 5: CARE Model (Restoration)
**System Logic:** `Stage5_CARE` -> `S5_Check`
**AI:** "Let's bring your needs to the centre. Where do you feel the 'cost' of caring most?"
**Sarah:** "I have no time for myself."
**AI (Reflective Prompt - C):** "What is one tiny, non-negotiable act of restoration you can gift yourself?"
**Sarah:** "I can ask my partner to take the kids on Saturday morning so I can sleep in."
**AI (Reflective Prompt - E):** "What is one small boundary you could set?"
**Sarah:** "No work emails after 6 PM."

**System Logic:** Capacity conceptually restored (Plan in place). Proceed to VALUE.

### 7. Stage 6: VALUE Model (Identity & Values)
**System Logic:** `Stage6_VALUE` -> `S6_Synthesis`
**AI:** "Who are you, and what do you stand for? If you were to introduce your truest self, what would you say?"
**Sarah:** "I am a creator, but I'm also a nurturer. I value Creativity, Family, and Autonomy."
**AI (Reflective Prompt - U):** "What happens when Family and Autonomy clash?"
**Sarah:** "That's exactly my conflict right now."
**AI (Synthesis):** "So, your Core Identity is a 'Creative Nurturer' who values Autonomy but feels restricted. Your mission is to find a way to honour both."

### 8. Stage 7: MONEY Model (Financial Self-Regulation)
**System Logic:** `Stage7_MONEY` -> `S7_Plan`
**AI:** "How does your spending align with your values of Creativity and Family?"
**Sarah:** "I spend a lot on convenience because I'm tired. It wastes money I could save for a sabbatical."
**AI (Action):** "What is one small thing you could do?"
**Sarah:** "Meal prep on Sundays to save money and stress."

### 9. Stage 8: ALIGN Model (Triage & Assignment)
**System Logic:** `Stage8_ALIGN` -> `S8_Assign`
**AI:** "Let's choose your path. Rate your need for: Career Clarity, Skills, or Wellbeing."
**Sarah:**
*   Career Clarity: 6
*   Skills: 4
*   Wellbeing: 9

**System Logic:** `Primary Suggestion` = Wellbeing (Highest Score).
**AI:** "To refine your path, where shall we begin?"
**Sarah:** "With restoring my energy and building sustainable rhythms." (Option B)

**System Logic:** `Option B` -> **REST Model** (Note: Flow text says REST, but PEACE is also an option. Based on "restoring energy", REST is the fit).
*Correction based on flow.txt:*
*   A) PAUSE (Regulation)
*   B) REST (Energy/Rhythms)
*   C) PEACE (Anxiety)
*   D) INVEST (Financial)
*   E) SPARK (Parenting)
*   *Sarah chooses B.*

### 10. Final Output
**System Logic:** `FinalOutput`
**AI:** "Based on everything we've explored... the pathway that stands out is the **Wellbeing** pathway, starting with the **REST** model. This model will help you rebuild your energy reserves, which directly addresses your vision of 'working without exhaustion'. Your diagnostic journey is complete."

---

## Summary of System Dynamics Used
1.  **Micro-Intervention (ROO):** Triggered in Stage 1 due to low readiness. Successfully raised readiness.
2.  **Triage Dashboard:** Executed after Stage 2. Cleared user as safe (no referral needed).
3.  **Conditional Branching:** Triggered after Stage 4 (RHYTHM) due to high Caring Load. Diverted to CARE model.
4.  **Re-Integration:** Returned to main flow (VALUE) after CARE intervention.
5.  **Algorithmic Assignment:** Correctly identified Wellbeing -> REST as the optimal starting point based on user input.
