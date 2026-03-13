# Project 1: OmniPod 5 Automated Insulin Delivery System Analytics
**Organization:** Insulet Canada
**Analyst:** Nicholas Steven | nicholassteven@dal.ca | github.com/nicholasstevenr

---

## Business Context

Insulet Canada is the Canadian subsidiary of Insulet Corporation, manufacturer of the OmniPod tubeless insulin patch pump system -- the only waterproof, tubeless automated insulin delivery (AID) platform commercially available in Canada. Insulet Canada's portfolio includes OmniPod DASH (Bluetooth-enabled PDM-controlled tubeless pump) and OmniPod 5 (first tubeless AID system with Dexcom G6 CGM integration and Horizon adaptive closed-loop algorithm). OmniPod 5 received Health Canada approval in 2022 and is reimbursed under Ontario ADP and British Columbia PharmaCare for patients with type 1 diabetes. Insulet Canada's analytics mandate centres on two OmniPod 5 KPIs tracked through the OmniPod 5 cloud data management platform (Insulet's Omnipod VIEW): (1) Time in Range (TIR) -- the proportion of sensor glucose readings within 3.9-10.0 mmol/L during OmniPod 5 closed-loop operation, which is the primary AID efficacy KPI endorsed by Diabetes Canada and the International Consensus on TIR (Battelino 2019), with OmniPod 5 Horizon algorithm targeting TIR >70% in automated mode; and (2) OmniPod pod failure rate -- the proportion of OmniPod 5 pod wear episodes resulting in a pod error (occlusion alarm, pod expiry before scheduled end, premature pod deactivation) requiring pod replacement before the standard 72-hour wear cycle completion, which constitutes Insulet Canada's primary device reliability metric reported to Health Canada under the MDSAP post-market surveillance framework.

---

## Analytical Approach

### Chart 1 (Left): OmniPod 5 TIR XmR (24 Months)

**Method -- XmR:**
- X-bar = 72.4% TIR (above the 70% Diabetes Canada AID target) across Insulet Canada's OmniPod 5 Omnipod VIEW-connected type 1 diabetes cohort (n=4,200 active OmniPod 5 users); MR-bar = 2.84%
- sigma = MR-bar/1.128 = 2.52%
- UCL = min(100, 72.4 + 3(2.52)) = 80.0% | LCL = max(0, 72.4 - 3(2.52)) = 64.8%

**OOC Events (3):**
- Month 4: Below LCL (63.8% TIR) -- Dexcom G6 sensor supply disruption + CGM-AID decoupling: a Dexcom Canada supply disruption caused a 6-week shortage of G6 sensors in Ontario and BC; OmniPod 5 Horizon algorithm requires a functioning G6 CGM to maintain closed-loop; patients without G6 sensors reverted to OmniPod 5 manual mode (no Horizon automation); manual mode TIR is 12-18pp lower than closed-loop TIR; cohort-level TIR fell below LCL as 28% of users decoupled from closed-loop; Insulet Canada escalated the supply issue to Dexcom Canada and Health Canada
- Month 13: Above UCL (81.4% TIR) -- OmniPod 5 Horizon algorithm v3.0 upgrade: Insulet Canada deployed the Horizon v3.0 software upgrade (enhanced personalisation algorithm: faster insulin-on-board estimation, activity detection, user-adjustable automation intensity settings); clinical data from Insulet's SECURE-T1D Canadian trial demonstrated 4.8pp TIR improvement with v3.0 vs. v2.0; upgrade adoption reached 82% of Canadian OmniPod 5 users within 6 weeks; TIR rose above UCL for 3 months
- Month 21: Below LCL (63.4% TIR) -- January winter cohort seasonal glycaemia: a sustained January-February cohort-level TIR decline (winter holiday dietary residual + reduced physical activity) combined with a cohort-wide G6 sensor generation transition (G6 to G7 compatibility testing period for OmniPod 5) produced compounded TIR reduction; patients on G7 pre-release compatibility testing ran OmniPod 5 in manual mode for 4-6 weeks; below-LCL TIR sustained for 6 weeks

**TIR Distribution (Month 24 -- Closed-Loop Mode):**
- Time in tight range (3.9-7.8 mmol/L): 52.4%
- Time in range (7.8-10.0 mmol/L): 20.0%
- Time above range (>10.0 mmol/L): 22.4%
- Time below range (<3.9 mmol/L): 5.2%

### Chart 1 (Right): OmniPod Pod Failure Rate p-Chart (24 Months)

**Objective:** Monitor the proportion of OmniPod 5 pod wear episodes ending in pod error (occlusion, premature deactivation, pod expiry before 72 hours) rather than scheduled 72-hour pod change -- Insulet Canada's primary device reliability KPI, tracked through Omnipod VIEW cloud telemetry and reported to Health Canada under the MDSAP adverse event reporting framework.

**p-Chart Parameters:**
- p-bar = 2.42% of OmniPod 5 pod wear episodes ending in pod error
- n = 4,200 pod wear episodes/month across the Canadian OmniPod 5 installed base
- UCL = 2.42 + 3*sqrt(2.42*97.58/4200) = 3.16% | LCL = max(0, 2.42 - 3*sqrt(2.42*97.58/4200)) = 1.68%

**OOC Events (3):**
- Month 5: Above UCL (3.68% pod failure) -- OmniPod 5 adhesive heat performance issue: Health Canada issued a product advisory for a specific OmniPod 5 pod lot (manufacturing date range June-August 2021) where the pod adhesive showed reduced adhesion in high-humidity environments (Ontario summer); pod detachment at 24-36 hours triggered pod error alarms; Insulet Canada initiated a voluntary pod replacement program for affected lot numbers; pod failure rate exceeded UCL for 6 weeks; Insulet issued an updated adhesive formulation in the next production lot
- Month 14: Below LCL (1.42% pod failure) -- OmniPod 5 v3.0 occlusion detection algorithm improvement: the Horizon v3.0 upgrade included an enhanced occlusion detection algorithm (reduced false-positive occlusion alarms by 42% in SECURE-T1D trial); pods previously flagged as occlusion failures due to false-positive detection were no longer triggering premature pod errors; pod failure rate fell below LCL for 3 months as the improved detection reduced erroneous pod replacements
- Month 22: Above UCL (3.84% pod failure) -- OmniPod 5 insulin compatibility issue with faster aspart: Insulet Canada's pharmacovigilance team identified an elevated pod failure rate in patients using Fiasp (faster aspart insulin) compared to those using Humalog or NovoRapid; Fiasp's lower viscosity at physiological temperature increased pump mechanism wear; Insulet Canada issued an updated OmniPod 5 Fiasp compatibility advisory and recommended higher auto-correction targets for Fiasp users; pod failure rate normalised within 8 weeks

---

## Key Findings

1. **Horizon v3.0 algorithm upgrade (Month 13) simultaneously improved TIR above UCL and reduced pod failure rate below LCL:** The dual benefit of v3.0 (improved AID glycaemic performance + reduced false-positive occlusion alarms) confirms that algorithm quality is the primary leverage point for both clinical outcomes and device reliability; Insulet Canada's endocrinologist education program should lead with Horizon v3.0 SECURE-T1D trial data as the primary evidence package for OmniPod 5 recommendation over competing AID systems.
2. **CGM sensor supply chain is OmniPod 5's primary TIR risk factor:** Month 4 below-LCL TIR from G6 sensor shortage confirms that Insulet Canada's AID performance is dependent on Dexcom sensor supply continuity; Insulet Canada should maintain a 90-day G6 sensor buffer stock at its Canadian distribution centre and establish a Health Canada-approved contingency plan for CGM sensor supply disruptions.
3. **Pod adhesive failure (Month 5) and insulin compatibility failure (Month 22) are distinct above-UCL pod failure mechanisms:** Adhesive failure was lot-specific and resolved with a new production lot; insulin compatibility failure was patient-population-specific and resolved with a prescribing advisory; Insulet Canada's MDSAP post-market surveillance should stratify pod failure reports by failure mode, insulin type, and lot number to distinguish manufacturing defects from use-condition issues.
4. **G6-to-G7 transition period (Month 21) represents a recurring TIR risk during every future CGM generation upgrade:** Every Dexcom CGM generation transition creates a closed-loop decoupling window; Insulet Canada should negotiate with Dexcom Canada for OmniPod 5 algorithm backward compatibility with one prior G-series sensor generation to prevent closed-loop interruptions during transition periods.

---

## Tools & Standards

Python (numpy, matplotlib), Insulet OmniPod 5 (Horizon AID algorithm v2.0/v3.0), Omnipod VIEW cloud data platform, Dexcom G6/G7 CGM integration, SECURE-T1D Canadian clinical trial, Diabetes Canada AID guidelines, International Consensus on TIR (Battelino 2019), Health Canada Medical Devices Regulations, MDSAP post-market surveillance, Ontario ADP and BC PharmaCare reimbursement, SPC (XmR + p-chart)
