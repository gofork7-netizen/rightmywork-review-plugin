# Method checklists for M5 (and the M7, M9 and M11 questions that depend on the design)

Read ONLY the sections for the designs you confirmed, and the one for the format. These are the
questions a methods examiner asks. They are prompts for the read, never rules to apply mechanically:
each finding still needs the document's own evidence, a search for anything that would answer it, and
an action. A source named here is a starting point to fetch in this session before any comment cites
it; nothing here is quoted from memory into a comment.

The one test across every design: **could a reader repeat, audit or check this from the text alone?**
Present is not sufficient; sufficient to act on is.

## Designs

### Quantitative (survey, observational, secondary data, modelling)
- Each construct operationalised: the measure, its source, its scale, and evidence it measures the
  construct (validity) and does so consistently (reliability) in THIS sample.
- Sample: population, frame, method, size and its basis (power analysis or a stated rule), response
  rate, and who is missing; claims limited to the population the sample can represent.
- Analysis plan named before results, matched to each question or hypothesis, with the level of
  measurement it needs; assumptions tested and reported; missing data handled and reported.
- Causal language only where the design identifies cause (randomisation, a natural experiment, a
  stated identification strategy); otherwise association, with confounders discussed.
- Many tests: correction or a stated reason; post hoc analyses labelled as such.
- Effect sizes and intervals beside significance; a non-significant result never read as "no effect".
- Model size against the sample (predictors per case, events per variable); model fit reported.
- calculations.md applies to every number printed.

### Qualitative (interviews, focus groups, ethnography, documents)
- The approach named and followed (thematic analysis, IPA, grounded theory, narrative, discourse,
  ethnography), with its procedure described, not just its name.
- Sampling logic stated (purposive, theoretical, snowball) and why the size suffices for THESE claims
  (saturation used in its own tradition's sense, or information power); recruitment and refusals.
- Data collection: guide or protocol, setting, duration, recording, transcription, translation and
  who checked it.
- Analysis traceable: codes to themes to claims, with an example; themes as claims about the data,
  not topic labels or interview questions; how disagreement or deviant cases were handled.
- Quality: credibility, transferability, dependability, confirmability (or the criteria the tradition
  uses), and how each was pursued; reflexivity where the researcher is part of the field.
- Claims about what participants believe kept distinct from claims about what is the case; counts
  ("many participants") given as numbers where the analysis has them.
- Ethics: approval, consent, anonymity in small or identifiable communities.

### Mixed methods
- Why both strands: the question that needs both; the design (convergent, explanatory sequential,
  exploratory sequential, embedded) and its priority and timing.
- Integration, the defining step: where the strands meet (sampling, data collection, analysis,
  interpretation), how (joint display, following a thread, merging), and the meta-inferences it
  yields; what happens when the strands disagree. Two reports side by side is not a mixed study.
- Each strand meets its own quality criteria (read both sections above).

### Systematic review or meta-analysis
- Protocol and registration; the question in a structured form; eligibility criteria with reasons.
- Search: every database, dates, the full string for at least one, grey literature, hand searching.
- Screening by more than one person, agreement, a flow of counts at every stage that adds up.
- Quality or risk-of-bias appraisal with a named tool, and its use in the synthesis.
- Synthesis method suited to the data (meta-analysis with heterogeneity and its model; narrative
  synthesis with a stated method); certainty of evidence; publication bias.
- Reporting standard: PRISMA 2020 (fetch the checklist).

### Scoping, narrative or integrative review
- The basis of selection stated even when not systematic: where, when, what was included and why.
- A synthesis that organises the field (by theme, debate, method, period), not a list of summaries.
- Claims about "the literature" scoped to what was read.

### Experimental or intervention study
- Allocation (randomised, how; concealed), control condition, blinding where possible.
- Outcomes and analysis pre-specified (registration or protocol); deviations reported.
- Flow of participants with losses at every stage; analysis population stated (intention to treat).
- Manipulation checks; fidelity of the intervention; adverse events where relevant.

### Case study
- Why this case or these cases (typical, extreme, critical, revelatory); the case's boundaries.
- Multiple sources of evidence and how they corroborate or conflict.
- The kind of generalisation claimed: to theory (analytic), not to a population.

### Theoretical, conceptual or argument-led work (essays, philosophy, theory papers)
- A thesis statement the reader can find; the argument's structure visible (premises, steps).
- Key terms defined and used in one sense; distinctions drawn where the argument depends on them.
- The strongest objections stated fairly and answered; the scope of the conclusion matched to the
  argument actually made.
- Sources used as evidence for claims about the field, read accurately.

### Computational, engineering or machine-learning work
- Data or benchmark described (source, size, splits, licence); no leakage between training and test.
- Baselines that are fair and current; metrics that fit the task; variance across runs or seeds.
- Ablations for the claimed components; threats to validity; failure cases.
- Reproducibility: code, parameters, environment, availability.

### Mathematical work
- Definitions before use; one meaning per symbol; statements precise about their conditions.
- Each proof complete, or its gaps named; every assumption used is stated; cited results checked
  against their source. Re-derive steps where possible (calculations.md, mathematics).

### Historical or archival work
- Sources and archives named; selection explained; source criticism (provenance, bias, silence).
- Periodisation justified; claims about causes and motives matched to what sources can show.

### Legal or doctrinal work
- Jurisdiction and the date the law is stated as at; primary sources ranked correctly; currency of
  each statute and case verified at run time (amended, repealed, overruled).
- Doctrinal method distinguished from socio-legal or empirical claims; normative claims argued.

### Practice-based or creative research
- The relation between the practice and the research question; what knowledge the practice produces.
- Documentation sufficient for a reader who did not see the work; the exegesis analyses, not narrates.

### Design science, action research or quality improvement
- Cycles or iterations described with what changed between them and why; evaluation against stated
  criteria; stakeholders' roles; the researcher's role in the change.

## Formats

- **Assignment or essay**: does it answer the question SET (ask for the question if it is not in the
  file)? An argument stated early and held; evidence used, not listed; the word limit; the marking
  criteria if supplied. Do not ask for a method chapter or an original contribution.
- **Proposal**: a problem worth answering, questions that the method can answer, feasibility (time,
  access, skills, cost), ethics, risks with mitigations, and the expected contribution stated modestly.
- **Journal article**: one clear contribution in the introduction, delivered by the results; the
  journal's scope and word limit; declarations (funding, conflicts, data availability, ethics).
- **Thesis or dissertation**: the level's expectation (a doctorate makes an original contribution to
  knowledge; a master's shows mastery of method); chapters that each do a job; a conclusion that answers
  every question. The examiner's questions (M14) are the viva's.
- **Report**: an executive summary that a decision-maker can act on alone; recommendations that follow
  from findings, each with who should act.
- **A single chapter**: judge it against its job in the whole work; ask for the thesis's aims and
  questions if the chapter's job depends on them; a chapter that cites the thesis's other parts is
  never faulted for their absence from the file. M2 traces only the links this chapter carries. A chapter
  in an edited book stands on its own: judge its own question and conclusion, and its fit to the book's
  theme.
- **Conference paper**: judged as a journal article within its shorter limit.
- **Grant application**: judged as a proposal, against the funder's criteria.
- **A revision answering reviewers**: every reviewer point answered in the text or argued against;
  nothing new introduced without saying so.

## Reporting standards (fetch before applying)

The EQUATOR Network (https://www.equator-network.org/reporting-guidelines/) holds the current
checklists. Fetch the one that matches before applying it, cite its item, and treat it as a lens for a
thesis rather than a mandate: CONSORT (randomised trials), STROBE (observational studies), PRISMA 2020
(systematic reviews), PRISMA-ScR (scoping reviews), COREQ (interviews and focus groups), SRQR
(qualitative research), GRAMMS (mixed methods), STARD (diagnostic accuracy), TRIPOD (prediction models),
ARRIVE (animal research), CHEERS (economic evaluations), CARE (case reports), SQUIRE (quality improvement).
If you cannot fetch a checklist in this session, do not cite its items: ask the author whether the
standard applies.
