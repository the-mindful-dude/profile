# Professional Profile

A structured, maintained source of truth for professional information and job-application materials.

This repository brings together the facts, experience, skills, education, project case studies, and reusable documents needed to prepare accurate applications. It is intended to make applying for relevant roles easier without relying on scattered notes or repeatedly rebuilding documents from scratch.

## Repository structure

```text
profile/
├── README.md
├── profile/
│   └── ABOUT-ME.md
├── experience/
│   └── EXPERIENCE.md
├── education/
│   └── EDUCATION.md
├── skills/
│   └── SKILLS.md
├── projects/
│   └── [one case-study file per project]
├── documents/
│   ├── DOCUMENT-STANDARDS.md
│   ├── cv/
│   ├── resumes/
│   ├── cover-letters/
│   └── portfolio/
└── templates/
    ├── EMAIL-TEMPLATE.md
    └── COVER-LETTER-TEMPLATE.md
```

- **profile/** — Professional identity, contact preferences, career summary, and positioning.
- **experience/** — Employment, freelance work, open-source contributions, volunteering, and other relevant experience. Clearly identify the nature of each engagement.
- **education/** — [EDUCATION.md](education/EDUCATION.md) records formal education status and self-directed professional learning.
- **skills/** — Technical skills, engineering practices, tools, and demonstrated areas of competence.
- **projects/** — One Markdown case-study file per project. Keep each project self-contained in its own file.
- **documents/** — [DOCUMENT-STANDARDS.md](documents/DOCUMENT-STANDARDS.md) defines Markdown, DOCX, and PDF usage, the white-and-gold visual system, typography, layout, and ATS guidance. Prepared outputs are organized by type.
- **templates/** — [EMAIL-TEMPLATE.md](templates/EMAIL-TEMPLATE.md) and [COVER-LETTER-TEMPLATE.md](templates/COVER-LETTER-TEMPLATE.md) provide concise, reusable professional correspondence templates.

The Markdown files in the profile, experience, education, skills, and projects folders are the primary records. Files in `documents/` are presentation-ready outputs derived from those records.

## Career Documents

The broad Senior Software Engineer materials are maintained in these files:

- [Master CV](documents/cv/master-cv.md) — comprehensive professional record with one page for each independent project. [DOCX](documents/cv/master-cv.docx) · [PDF](documents/cv/master-cv.pdf)
- [Senior Software Engineer resume](documents/resumes/senior-software-engineer-resume.md) — concise, role-neutral resume. [DOCX](documents/resumes/senior-software-engineer-resume.docx) · [PDF](documents/resumes/senior-software-engineer-resume.pdf)
- [Engineering portfolio](documents/portfolio/engineering-portfolio.md) — introduction and five recruiter-friendly case studies. [DOCX](documents/portfolio/engineering-portfolio.docx) · [PDF](documents/portfolio/engineering-portfolio.pdf)

## Professional positioning

The materials should communicate practical software-engineering ability: understanding a problem, translating requirements into a sound design, making and explaining technical decisions, implementing systems, and validating the result.

AI-assisted engineering is part of this professional profile and should be presented as an engineering capability—not simply as familiarity with AI tools or the ability to generate code.

Describe this capability through evidence of:

- **Engineering ownership:** retaining responsibility for requirements, architecture, technical decisions, code quality, and delivery.
- **Requirements and context design:** translating goals into precise instructions, constraints, acceptance criteria, and implementation context.
- **Agent orchestration:** assigning bounded tasks, coordinating specialised agents or workflows, managing dependencies, and integrating their output.
- **Architecture-guided implementation:** using module boundaries, interfaces, contracts, and established design decisions to keep work coherent.
- **Review and validation:** inspecting generated changes, checking assumptions, running appropriate tests and static checks, and correcting defects before accepting work.
- **Maintainability and risk control:** considering security, reliability, scalability, consistency, and long-term ownership rather than optimising only for speed.

Describe the actual workflow and the user's own contribution. Do not imply that agents independently own engineering decisions, or claim productivity gains, quality improvements, or other metrics without evidence.

## Project case-study standard

This standard applies to the detailed records in `projects/`. Career documents summarise those records in plain language; see [document standards](documents/DOCUMENT-STANDARDS.md#9-career-document-content).

Each project should be documented in a single file under `projects/`. A case study should explain the engineering substance of the work, not merely repeat a repository description or list technologies.

Use the sections that apply:

1. **Overview** — What the system is and what it is intended to do.
2. **Context and motivation** — The problem, need, or design goal behind it.
3. **Role and contribution** — What was personally designed, implemented, maintained, reviewed, or contributed.
4. **Architecture and system design** — Main components, boundaries, interfaces, data flow, and how the system fits together.
5. **Technical decisions and trade-offs** — Important choices, alternatives considered, and reasons for the chosen approach.
6. **Implementation** — Significant engineering work, difficult areas, and how they were addressed.
7. **Technology in context** — Explain how important languages, frameworks, infrastructure, and tools are used; avoid an unexplained technology inventory.
8. **AI-assisted workflow** — Include where relevant, making clear what was delegated, what was reviewed, and which decisions remained human-owned.
9. **Quality and evidence** — Testing, validation, security considerations, demonstrations, measurable outcomes, or other verifiable evidence.
10. **Status and links** — Distinguish implemented and working functionality from prototypes, experiments, planned work, and unfinished areas.

Do not exaggerate ownership or describe planned functionality as completed. Where work was collaborative, identify the contribution accurately. Prefer concrete technical explanation and verifiable evidence over broad claims.

## Career-document standards

Keep a comprehensive **master CV** as the full record of relevant experience, education, skills, achievements, and contributions. Create a separate, targeted **resume** for each role or job family. A targeted resume is a selection of relevant evidence from the master record, not a rewritten career history.

Maintain these formats:

- **Markdown (`.md`)** for the editable source of professional facts, case studies, and reusable text.
- **Word (`.docx`)** for documents that need final editing or employer-specific tailoring.
- **PDF (`.pdf`)** for final application copies when the employer accepts PDF.

Use consistent filenames that identify the document and, where relevant, its target role and version. Keep source material accurate before producing or updating exported documents.

### Visual and ATS guidance

Use a restrained, professional visual style: white page background, readable dark text, and limited warm amber, golden-yellow, or muted orange accents. The design should feel clear and mature, not decorative or crowded.

For resumes and other documents that may be parsed by applicant-tracking systems (ATS):

- Use a single-column layout and conventional section headings.
- Keep contact details in the document body, not only in headers or footers.
- Prefer standard fonts, clear hierarchy, selectable text, and consistent dates.
- Avoid sidebars, tables for layout, text boxes, icons, skill bars, charts, and decorative graphics.
- Use concise, role-relevant wording and terminology that accurately reflects the vacancy and the candidate's experience.
- Check the exported PDF for selectable text, reading order, spacing, and page breaks.

Follow an employer's requested file format and application instructions where they differ from these defaults. A clean, readable document takes priority over visual styling.

### Cover letters and application emails

Maintain reusable base templates, but tailor each cover letter to the role and employer. Connect the employer's needs to relevant experience and evidence; do not rely on generic claims or simply restate the resume.

Keep application emails concise. State the role, identify the attached documents, and provide a clear professional close. The email should complement—not duplicate—the cover letter.

## Accuracy and maintenance

- Treat this repository as the canonical record; update source information when facts change.
- Separate verified facts from estimates, plans, and assumptions.
- Use consistent role titles, organisation names, dates, and project status across all documents.
- Prefer specific examples and evidence over unsupported adjectives or self-ratings.
- Tailor documents to the vacancy without inventing experience, skills, responsibilities, results, or qualifications.
- Review the complete document after every significant update, including formatting and exported files.
- Keep outdated versions from being mistaken for current application documents.

## Privacy

This repository is public. Every committed file must be treated as publicly accessible.

Do not commit passwords, tokens, identity numbers, banking information, private residential details, another person's private contact information, confidential employer/client material, or private records. Include personal contact details only when they are deliberately intended for public display. Keep private application copies and sensitive supporting documents outside this public repository, and add those details locally when preparing an application.

## Working with AI assistants

An AI assistant may help organise information, draft case studies, tailor documents, or prepare exports. It must use the repository as the source of truth and preserve the standards above.

Before writing factual claims, it should distinguish confirmed information from missing details and ask for clarification when necessary. It must not fill gaps with plausible-sounding assumptions, inflate contributions, silently remove important technical depth, or turn planned features into completed achievements. Changes should remain focused, consistent with the existing structure, and reviewable.
