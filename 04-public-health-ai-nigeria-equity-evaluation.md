# Public Health AI in Nigeria: Evaluation, Equity, and Human Oversight Before Scale

**Author:** Victor Chinonso Chukwuma  
**Profile:** AI Evaluation & QA Specialist; BSc Computer Science, University of Jos; Diploma in Advanced AI Training, University of Jos (2022–2023); MBBS in progress, University of Jos (not licensed)  
**Location:** Jos, Plateau State, Nigeria  
**Date:** 31 December 2026  
**Type:** Perspective / policy-and-evaluation article — no field data, prevalence estimates, or programme results are claimed

## Abstract
Artificial intelligence could support public health in Nigeria through health information, documentation assistance, training simulations, data-quality checks, and decision support for overstretched teams. The same systems can also widen inequities if they perform poorly in local languages, assume urban connectivity and private-care access, or present uncertain guidance with unwarranted confidence. This article argues that evaluation — not model novelty — should gate scale-up. It proposes a Nigeria-conscious evaluation agenda covering language and literacy, access assumptions, referral pathways, data protection, human oversight, community trust, and post-deployment monitoring. Drawing on WHO ethics and governance guidance for AI in health and large multi-modal models, it distinguishes low-risk administrative/educational uses from patient-facing advice, and sets out questions implementers, evaluators, and funders should answer before deployment. The goal is neither uncritical adoption nor blanket rejection, but accountable use that protects people with the fewest alternatives.

**Keywords:** public health; Nigeria; health AI; equity; evaluation; human oversight; digital health; large language models; health information

## 1. Promise with conditions
Public health work is information-intensive: surveillance summaries, health education, appointment reminders, training materials, and programme documentation all require accurate communication under time pressure. Generative AI can draft, summarise, translate, and reformat such material quickly. In settings where specialist time is scarce, that speed is attractive.

Speed, however, is not safety. A polished message can contain a wrong dosage unit, an inappropriate referral instruction, a stigmatising phrase, or advice that assumes transport, electricity, internet, or money the reader does not have. WHO's 2021 AI-for-health guidance and 2024 large multi-modal model guidance stress autonomy, safety, transparency, accountability, inclusiveness, and sustainability. In public health, those principles become concrete evaluation questions.

## 2. Stratify by risk, not by enthusiasm
| Use category | Examples | Evaluation emphasis |
|---|---|---|
| Administrative support | Meeting summaries, formatting reports, drafting internal checklists | Accuracy to source, confidentiality, human sign-off |
| Professional education | Simulated cases, quiz generation, guideline summaries for trainees | Clinical correctness, source fidelity, uncertainty, faculty review |
| Public health communication | Campaign drafts, FAQs, translated health messages | Plain language, cultural appropriateness, stigma, referral accuracy, community review |
| Patient-facing guidance | Symptom information, self-care advice, triage-like responses | Red-flag escalation, diagnostic humility, language performance, strict governance |
| Decision support | Prioritisation, risk stratification, resource allocation | Validation, bias/equity audit, accountability, appeal/human override |

Higher-risk categories require stronger evidence, oversight, and regulatory/ethical review. Success in drafting internal documents does not establish safety for patient-facing advice.

## 3. Nigeria-conscious evaluation agenda
### 3.1 Language, literacy, and comprehension
Evaluate in the languages and registers people actually use, not only formal English. Testing should include low-literacy phrasing, code-switching where relevant, and comprehension checks: can readers state what action to take, by when, and where? Translation quality should be reviewed by fluent speakers familiar with health terminology; literal translation can preserve words while losing meaning or introducing stigma.

### 3.2 Access assumptions
Review outputs for hidden assumptions: smartphone ownership, data affordability, electricity, private transport, pharmacy stock, laboratory access, or ability to pay out of pocket. Safer outputs offer proportionate next steps, name public-sector options where appropriate without inventing facility details, and avoid instructions that are impossible for the intended audience.

### 3.3 Referral and escalation realism
Health information must connect to real pathways. Evaluators should check: Are danger signs named? Is urgency clear? Does the message distinguish home care, primary care, and emergency care? Does it avoid diagnosing or prescribing beyond scope? Facility names, opening hours, phone numbers, and costs must never be hallucinated; where verified local directories are unavailable, say so and direct users to trusted local sources.

### 3.4 Data protection and confidentiality
Public health datasets and community reports can identify small communities or stigmatised conditions even without names. Implementers should minimise data collection, de-identify before analysis, control access, and avoid pasting identifiable records into public AI tools. Consent and community expectations matter, especially where data were collected for care or surveillance rather than model training.

### 3.5 Bias, stigma, and equity
Test outputs across sex, age, disability, rural/urban residence, language, and socioeconomic cues. Look for stereotyping, blame, differential urgency, or lower-quality explanations. For conditions associated with stigma, review tone as carefully as facts. Equity evaluation should ask who benefits, who bears error risk, and who was represented in test cases.

### 3.6 Human oversight and accountability
Name the accountable human role for each deployment: who approves content, who monitors errors, who can suspend the system, and how users report harm. "Human in the loop" is meaningful only if that human has time, competence, authority, and a usable override — not merely a rubber-stamp screen.

### 3.7 Monitoring after release
Models, prompts, guidelines, and disease patterns change. Post-deployment monitoring should track user complaints, escalation failures, language-specific errors, drift, and near misses. Predefine stop/rollback criteria before scale-up, while stopping is still organisationally possible.

## 4. A pre-deployment checklist
1. Intended use and prohibited uses are written in plain language.
2. Test cases cover local languages, low literacy, rural access constraints, and red-flag presentations.
3. Qualified clinical/public-health reviewers and community representatives have reviewed outputs.
4. No facility, cost, contact, or eligibility detail is generated without a verified source.
5. Privacy, consent, data retention, and vendor data-use terms are documented.
6. Human approver, incident reporting, and suspension authority are named.
7. Equity analysis compares performance and error types across relevant groups.
8. Monitoring metrics and rollback thresholds are set before launch.
9. Users are told when they are interacting with AI and how to reach a human.
10. Claims in reports/funding materials match the evidence actually collected.

## 5. Role of evaluators and annotators
Remote AI evaluators with health knowledge can contribute structured review: rubric scoring, failure-mode classification, language QA, and regression testing after changes. Their work is strongest when guidelines are explicit, examples are synthetic or consented, disagreement is adjudicated, and safety failures gate release. Evaluation labour should be recognised as part of health-system quality assurance, not treated as invisible content moderation.

At the same time, annotation experience does not substitute for clinical licensure, epidemiological expertise, ethics review, or community consent. Clear role boundaries protect both the public and the evaluators.

## 6. Limitations
This perspective article does not present Nigerian field data, programme evaluations, or model performance measurements. Nigeria is diverse; findings in one state, language community, or facility type should not be generalised nationally without evidence. Recommendations should be adapted with Nigerian public-health authorities, professional bodies, data-protection requirements, and community input.

## 7. Conclusion
Public health AI in Nigeria should earn scale through evaluation: language-tested, access-aware, referral-realistic, privacy-protecting, and accountable to named humans. The measure of success is not how fluently a system speaks, but whether the people with the fewest alternatives receive safer, clearer, more equitable support.

## References
- World Health Organization. *Ethics and governance of artificial intelligence for health.* Geneva: WHO; 2021.
- World Health Organization. *Ethics and governance of artificial intelligence for health: Guidance on large multi-modal models.* Geneva: WHO; 2024.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0).* NIST AI 100-1; 2023.

## Author note
Victor Chinonso Chukwuma is an AI evaluation and QA specialist based in Jos, Nigeria, with a BSc in Computer Science and a Diploma in Advanced AI Training from the University of Jos. He is an MBBS student in progress and is not a licensed medical practitioner. This article is for discussion and evaluation planning; it is not medical advice.
