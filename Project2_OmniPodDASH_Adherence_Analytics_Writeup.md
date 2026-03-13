# Project 2: OmniPod DASH Adherence & Bolus Analytics
**Organization:** Insulet Canada
**Analyst:** Nicholas Steven | nicholassteven@dal.ca | github.com/nicholasstevenr

---

## Business Context

Insulet Canada's OmniPod DASH system -- the Bluetooth-connected PDM-controlled tubeless insulin patch pump without integrated CGM or closed-loop automation -- remains the foundational product in Insulet Canada's Canadian portfolio, used by patients with type 1 and insulin-requiring type 2 diabetes who prefer tubeless delivery without the AID complexity of OmniPod 5. OmniPod DASH is reimbursed under Ontario ADP (type 1 diabetes, adults and children), BC PharmaCare, and the Non-Insured Health Benefits (NIHB) program for eligible First Nations and Inuit patients. Insulet Canada's analytics mandate for OmniPod DASH focuses on insulin delivery adherence -- specifically the extent to which patients are using the system's bolus delivery functions as prescribed rather than relying exclusively on basal insulin delivery. The two KPIs are: (1) bolus delivery compliance rate -- the proportion of OmniPod DASH active wear episodes where the patient delivered at least one manually programmed mealtime bolus per day (the minimum required by Diabetes Canada's glucose management guidelines for insulin pump therapy), tracked through Omnipod VIEW cloud data as a primary adherence quality indicator for Insulet Canada's patient support programs; and (2) missed meal bolus rate -- the proportion of meal events (estimated from carbohydrate notification entries in the OmniPod DASH PDM food diary) where no corresponding bolus was programmed within 15 minutes of the meal event, which represents the primary insulin underdelivery signal monitored by Insulet Canada's clinical education team and endocrinologist partner network.

---

## Analytical Approach

### Chart 2 (Left): Bolus Delivery Compliance Rate XmR (24 Months)

**Method -- XmR:**
- X-bar = 84.2% of OmniPod DASH active wear episodes with at least one daily mealtime bolus delivered (per Omnipod VIEW cloud telemetry); MR-bar = 2.84%
- sigma = MR-bar/1.128 = 2.52%
- UCL = min(100, 84.2 + 3(2.52)) = 91.8% | LCL = max(0, 84.2 - 3(2.52)) = 76.6%

**OOC Events (3):**
- Month 4: Below LCL (74.8% compliance) -- COVID lockdown social disruption + meal pattern irregularity: the COVID lockdown disrupted structured mealtimes for OmniPod DASH users; irregular work-from-home eating patterns reduced daily meal event frequency and predictability; patients relying on structured mealtime cues for bolus reminders missed bolus triggers; Omnipod VIEW cohort-level daily bolus frequency fell from 2.8 to 1.6 boluses per day; Insulet Canada's patient support team deployed a COVID-period meal bolus reminder campaign through the OmniPod app
- Month 13: Above UCL (92.8% compliance) -- Insulet MyOmniPod 2.0 app bolus reminder feature: Insulet Canada deployed MyOmniPod 2.0, featuring a programmable mealtime bolus reminder (patient-set daily reminder times with push notification to the PDM bluetooth-linked smartphone); patients using the reminder feature showed 14.2pp higher daily bolus compliance rates vs. non-users; OmniPod VIEW cohort adoption of the reminder feature reached 64% within 8 weeks; compliance rose above UCL for 3 months
- Month 21: Below LCL (74.2% compliance) -- Patient population shift to OmniPod 5: as Ontario ADP began funding OmniPod 5 in 2022, Insulet Canada's highest-adherent DASH users (younger, tech-engaged type 1 patients with established bolus habits) transitioned to OmniPod 5; the remaining DASH cohort shifted toward older, less technology-engaged patients and type 2 insulin users; cohort-level bolus compliance declined as the patient mix changed; Insulet Canada's DASH support program was redesigned for the new patient profile

**DASH Bolus Pattern (Month 24):**
- Mealtime bolus (carbohydrate-matched): 48.4%
- Correction bolus (hyperglycaemia): 28.4%
- Combined meal + correction: 14.4%
- No bolus (basal-only day): 8.8%

### Chart 2 (Right): Missed Meal Bolus Rate p-Chart (24 Months)

**Objective:** Monitor the proportion of meal events (carbohydrate notifications entered in the OmniPod DASH PDM food diary) where no corresponding mealtime bolus was programmed within 15 minutes -- Insulet Canada's primary insulin underdelivery signal, monitored through Omnipod VIEW cohort analytics and used by the Insulet clinical education team to trigger targeted patient coaching for high-miss-rate users.

**p-Chart Parameters:**
- p-bar = 12.4% of meal diary entries with no corresponding bolus within 15 minutes
- n = 2,840 meal diary entries/month across the Omnipod VIEW-connected DASH cohort
- UCL = 12.4 + 3*sqrt(12.4*87.6/2840) = 14.2% | LCL = max(0, 12.4 - 3*sqrt(12.4*87.6/2840)) = 10.6%

**OOC Events (3):**
- Month 5: Above UCL (15.8% missed bolus) -- COVID irregular meal patterns: COVID lockdown irregular eating patterns that depressed bolus compliance (Month 4) also directly increased missed meal bolus rate; patients entering food diary entries without subsequently programming boluses increased from 9.4% to 15.8%; Insulet Canada's clinical education team identified via Omnipod VIEW that unstructured snacking (multiple small carbohydrate entries per day) was the primary missed bolus trigger -- patients entered diary entries for snacks but did not programme boluses for sub-20g carbohydrate snacks
- Month 14: Below LCL (9.4% missed bolus) -- Insulet DASH bolus wizard + 15g threshold alert: Insulet Canada deployed the DASH bolus wizard update (v4.2): a PDM-native carbohydrate-to-bolus calculation suggestion (requiring only carbohydrate entry and PDM confirmation to deliver the calculated mealtime bolus); the 15-minute no-bolus alert was also enabled by default; the combination of automated bolus calculation and active no-bolus alert reduced missed mealtime boluses below LCL for 3 months
- Month 22: Above UCL (15.4% missed bolus) -- NIHB patient onboarding surge + low technology literacy: Insulet Canada's NIHB program coordinator onboarded 280 new OmniPod DASH patients from remote First Nations communities in Ontario and Manitoba through a telemedicine diabetes management partnership; these patients had limited prior insulin pump experience and low OmniPod DASH PDM food diary usage rates; missed bolus rates at NIHB-onboarded patient accounts exceeded UCL for 6 weeks; Insulet Canada deployed a dedicated NIHB patient education coordinator and partnered with the community diabetes nurses for in-community OmniPod DASH training

---

## Key Findings

1. **MyOmniPod 2.0 bolus reminder (Month 13) produced above-UCL compliance with 64% adoption in 8 weeks:** Above-UCL bolus compliance from programmable mealtime reminders confirms that bolus omission is primarily a reminder/habit gap -- not patient reluctance to bolus; Insulet Canada should standardise bolus reminder activation as the default OmniPod DASH setup configuration at new patient starts, not an optional feature to be discovered later.
2. **DASH bolus wizard + 15-minute alert (Month 14) produced the only below-LCL missed bolus rate:** Automated carbohydrate-to-bolus calculation reduced the cognitive effort required to deliver a meal bolus (from manual calculation to single PDM confirmation); Insulet Canada should position the bolus wizard as the primary compliance intervention for non-AID insulin pump therapy, ahead of patient education programs, based on its demonstrated below-LCL outcome.
3. **Patient population shift to OmniPod 5 (Month 21) produces systematic below-LCL bolus compliance in the residual DASH cohort:** The below-LCL compliance from AID transition is a structural patient mix shift, not an operational failure; Insulet Canada's DASH patient support program must be redesigned specifically for the current DASH population (older patients, type 2 insulin users, lower technology engagement) rather than the original type 1 early-adopter profile.
4. **NIHB new patient onboarding (Month 22) demonstrates that missed bolus rate is sensitive to patient technology literacy and in-community training access:** Above-UCL missed bolus from NIHB onboarding confirms that remote community patients require dedicated in-community training resources, not just telemedicine onboarding; Insulet Canada should partner with NIHB diabetes nurses in advance of new patient activations and pre-position community-based OmniPod DASH training resources before system activation.

---

## Tools & Standards

Python (numpy, matplotlib), Insulet OmniPod DASH system (v4.2 bolus wizard), MyOmniPod 2.0 app bolus reminder, Omnipod VIEW cloud data platform, Ontario ADP insulin pump reimbursement, BC PharmaCare, Non-Insured Health Benefits (NIHB) program, Diabetes Canada insulin pump therapy guidelines, carbohydrate-to-bolus calculation (bolus wizard), MDSAP post-market surveillance, SPC (XmR + p-chart)
