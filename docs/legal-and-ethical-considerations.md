# PacketClarity legal and ethical considerations

**Scope agreed on 14 December 2026 for the BSc Cyber Security project.**
These requirements guide future design and testing. Stage 1 implements no
collection or detection. This document grants no permission to run a study.
The university's applicable policies and approval route still need confirmation.

## Authorised testing boundary

Start with synthetic flow records and approved, appropriately licensed
research datasets. Review provenance, permitted uses, privacy and retention
before using a third-party dataset. Offline training or evaluation on
approved feature tables does not extend the live monitoring boundary.

| Situation | Project decision |
| --- | --- |
| The test computer originates a connection or receives traffic addressed to its own endpoint | Eligible for passive observation during an authorised session, subject to minimisation and the checks below. |
| A packet is visible to the interface but belongs to other devices, is forwarded or mirrored, or cannot be attributed to the local endpoint | Exclude it. Stop if the collector cannot reliably enforce the boundary. Interface visibility alone is insufficient. |
| An imported PCAP or PCAPNG contains traffic from multiple devices or has unclear provenance | Reject it. Only consider authorised, pre-screened local endpoint evidence under the agreed protocol. |
| A report asks whether another device or address is vulnerable | Use approved existing evidence only. Record an inconclusive outcome if evidence is insufficient. Never probe the device. |

Network-wide monitoring, promiscuous mode and active external scanning are
prohibited in this version, including during demonstrations and validation.
Use a controlled test computer with a documented owner, permitted users,
session window and stop conditions. Obtain any required system and network
operator permissions. Access to a university, home or shared network alone
does not authorise a test. Keep other users' sessions out of scope.

## UK legal review before collection

The following laws address different risks. The project boundaries above
apply even where a specific statutory offence would not arise. Check the
current law and the proposed data flow with the university before live work.

### Personal information

Apply the UK GDPR and Data Protection Act 2018 as amended, including
applicable changes under the Data (Use and Access) Act 2025.
[ICO guidance on research provisions](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/the-research-provisions/)
explains the conditions for research use. A student project has no automatic
exemption. A local connection can reveal another person's identity or
behaviour. [IP addresses and linkable identifiers](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/personal-information-what-is-it/what-is-personal-information-a-guide/)
can be personal information. Treat pseudonymised records as personal data
where re-identification remains possible.

- Identify the controller with the supervisor and university data protection
  officer. Document the purpose and applicable Article 6 lawful basis for
  each use, including collection, feedback and retraining, before processing.
  Assess any special category or criminal offence data separately. Avoid
  collecting it and pause for specialist review if it is encountered.
- Apply the [data protection principles](https://ico.org.uk/for-organisations/advice-for-small-organisations/getting-started-with-gdpr/data-protection-principles-definitions-and-key-terms/).
  Explain processing, access, retention, rights and contact routes to
  affected people as required. Record decisions and consult the controller
  before any new use. Check the [grounds for research processing](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/the-research-provisions/how-do-the-ras-provisions-affect-the-principles-and-grounds-for-processing/)
  separately from consent to participate.
- Screen for privacy risks before any live trial. The controller must
  complete a [data protection impact assessment](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/when-do-we-need-to-do-a-dpia/)
  before processing likely to create a high risk to individuals' rights
  and freedoms. Escalate unresolved risks before proceeding.

### Access and interception

The Computer Misuse Act 1990 covers knowingly unauthorised access under
[section 1](https://www.legislation.gov.uk/ukpga/1990/18/section/1)
and certain unauthorised acts involving intent or recklessness about
impairment under [section 3](https://www.legislation.gov.uk/ukpga/1990/18/section/3).
Stay within documented permission. A detection alert provides no authority
to access, interfere with or investigate another computer directly.

The Investigatory Powers Act 2016 addresses unlawful interception in
[section 3](https://www.legislation.gov.uk/ukpga/2016/25/section/3).
[Section 4](https://www.legislation.gov.uk/ukpga/2016/25/section/4)
includes the question of whether communication content becomes available
to someone other than the sender or intended recipient.
[Section 6](https://www.legislation.gov.uk/ukpga/2016/25/section/6)
sets out lawful authority. Applicability depends on the system, parties,
method and statutory exceptions. Device ownership alone cannot settle
that assessment. Check the collection method before access, even if no
content would be saved. If authority is uncertain, use synthetic data.

## Data minimisation throughout the experiment

1. **Plan each session.** Record the question, minimum fields, time limit,
   authorised reviewers and deletion date. Keep collection off until the
   operator starts it, indicate when it is active and allow immediate stop.
2. **Reduce data at collection.** Prefer local flow summaries in memory.
   Justify even basic fields such as direction, protocol, duration and
   byte counts against the research question. Avoid message content, URLs,
   DNS query text and credentials. Do not persist raw packets. Discard
   temporary identifiers as soon as their approved purpose ends.
3. **Limit disclosure.** Keep processing local. Use structured feedback and
   local evidence references. Exclude raw traffic, identifying details and
   secrets from reports, logs, screenshots, Git and external services.
   Restrict access and encrypt approved stored evidence and backups.
4. **Validate independently.** Separate observed behaviour from claims
   about intent or authorisation. Keep inconclusive or rejected reports
   out of trusted training data. Use synthetic or approved offline examples
   for poisoning experiments. Preserve the baseline, protect test data and
   assess candidate models before any replacement.
5. **Close the session.** Stop on scope uncertainty or unintended capture.
   Restrict access, report suspected exposure promptly through university
   incident procedures and follow instructions on preservation or deletion.
   Record only necessary incident details. Apply agreed deletion dates to
   working copies and backups. Preserve reviewed, sanitised results for
   assessment after checking for re-identification risk.

## University research ethics

Before recruiting participants, accepting real community reports or
collecting live data, confirm the review route with the supervisor. Check
the institution's research ethics, IT acceptable-use, data management
and AI disclosure policies. Record the decision, conditions and approval
reference or documented determination that review is unnecessary.
University ethics clearance, permission to use systems and the lawful
basis for processing are distinct decisions.

Where participants are involved, explain the purpose, risks, data uses,
voluntary participation, withdrawal procedure and any limits after
anonymisation. Follow the approved consent process. Avoid pressure on
classmates and give participants a contact for concerns. The
[UKRI ESRC guidance on consent](https://www.ukri.org/councils/esrc/guidance-for-applicants/research-ethics-guidance/consent/)
is a general reference. The university determines the applicable process.

Report false positives, uncertainty and negative results. Avoid attributing
misconduct to individuals from a model prediction. Document dataset and
model provenance, licences, versions, hashes where applicable, and the
roles of the researcher and AI assistance in the [development log](development-log.md).

## Future design and verification

Keep the collector replaceable. Its output should contain only approved
local flow features. Downstream components must work without direct access
to an interface or raw packets. If a model needs unavailable or excessive
features, document the mismatch and reassess suitability.

Before any authorised live trial, test with synthetic inputs that local
flows are accepted, unrelated or ambiguous traffic is rejected, collection
stops on loss of scope, and excluded fields never reach storage, logs or
feedback. Verify that validation initiates no external probes. These are
future acceptance checks. No such runtime tests have taken place.

Any future network-wide version needs a separate proposal, written
authorisation, renewed legal and ethics assessment and new tests. No
configuration option may expand the current version's scope.
