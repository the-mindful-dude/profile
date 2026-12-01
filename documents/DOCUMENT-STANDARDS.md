# Document Standards

This document defines the format, typography, colour, layout, and export rules for professional materials maintained in this repository. The visual direction is **white with restrained golden-yellow accents**: clear, calm, mature, and professional.

## 1. Source and Delivery Formats

Use the following format roles consistently:

| Format | Purpose | Source of truth |
|---|---|---|
| Markdown (`.md`) | Editable professional facts, project records, templates, and document content | Canonical source in this repository |
| Word (`.docx`) | Editable, employer-specific application documents and final layout adjustments | Generated from verified Markdown content |
| PDF (`.pdf`) | Final documents submitted or shared when PDF is accepted | Exported from the reviewed DOCX or layout source |

Do not treat an exported DOCX or PDF as the canonical record. Correct the Markdown source first, then regenerate affected outputs.

### File naming

Use descriptive, predictable names:

- `CV-[Role]-[Company].docx`
- `CV-[Role]-[Company].pdf`
- `Cover-Letter-[Company]-[Role].docx`
- `Cover-Letter-[Company]-[Role].pdf`
- `Portfolio-[Purpose].pdf`

Use lowercase kebab-case for general repository Markdown files, except where an established filename convention already exists. Do not commit private, employer-specific application documents to this public repository unless they are deliberately intended for public access.

## 2. Visual Direction

### Design principles

- White is the primary page and canvas colour.
- Golden yellow is an accent, not a dominant background.
- Use dark neutral text for readability.
- Keep the layout restrained, spacious, and consistent.
- Use colour to establish hierarchy or highlight a small detail—not as decoration.
- Prefer clean typography and alignment over icons, illustrations, gradients, or ornamental elements.

The design should remain professional when printed in grayscale.

### Colour palette

| Role | Colour | Hex | Usage |
|---|---|---|---|
| Primary background | White | `#FFFFFF` | Page and document canvas |
| Main text | Charcoal | `#242424` | Body copy and primary headings |
| Secondary text | Slate grey | `#62666D` | Metadata, dates, captions |
| Golden accent | Muted golden yellow | `#C49A2C` | Fine rules, small heading accents, restrained highlights |
| Deep gold | Dark golden brown | `#806018` | Small accent text when contrast is needed |
| Soft gold tint | Pale warm gold | `#F6F0DF` | Occasional subtle callout or section background |
| Divider | Light warm grey | `#E7E4DC` | Fine separators and understated borders |

Do not use golden yellow for large areas of body text. Avoid bright neon yellow, saturated orange, heavy black panels, and multiple competing accent colours. Maintain sufficient contrast for all text.

## 3. Typography

Use a restrained sans-serif type system.

Preferred fonts:
1. Aptos
2. Arial
3. Calibri

Use a widely available fallback if the preferred font is unavailable. Do not rely on a custom font that may be missing on the recipient’s system.

Suggested hierarchy for A4 documents:

| Element | Suggested size | Treatment |
|---|---:|---|
| Name / document title | 22–28 pt | Semibold, charcoal |
| Main section heading | 12–14 pt | Semibold, charcoal; optional gold rule |
| Subheading | 10.5–11.5 pt | Semibold, charcoal |
| Body text | 10–11 pt | Regular, charcoal |
| Metadata / contact line | 9–10 pt | Regular, slate grey |

Use consistent heading styles rather than manually formatting each heading. Avoid excessive bold, all-caps headings, underlining, decorative letter spacing, and multiple font families.

## 4. Page and Layout Rules

- Default page size: A4.
- Default margins: approximately 18–22 mm.
- Use a clear single-column reading order for CVs and application documents.
- Keep paragraphs short and use bullets for responsibilities or evidence where they improve scanning.
- Use consistent date formatting throughout a document.
- Keep section spacing consistent and avoid cramped content.
- Avoid widows, orphans, awkward page breaks, and isolated headings at the bottom of a page.
- Keep contact information in the document body, not exclusively in headers or footers.
- Use live text rather than images of text.
- Use hyperlinks sparingly and label them clearly.

## 5. CV and ATS Compatibility

CVs and resumes must prioritise parsing, readability, and relevance over visual complexity.

For ATS-oriented documents:

- Use one column and conventional section headings.
- Avoid tables used for page layout, sidebars, text boxes, floating elements, skill bars, charts, icons, and decorative graphics.
- Use standard fonts and selectable text.
- Keep role titles, organisation names, locations, and dates in a predictable order.
- Use ordinary bullet characters and clear section hierarchy.
- Include relevant keywords naturally and only when supported by actual experience.
- Do not use colour or visual indicators as a substitute for written skill descriptions.
- Follow the employer's requested file format and submission instructions.

A restrained gold line or small heading accent is acceptable only when it does not interfere with reading order or parsing. If uncertain, use a plain black-and-white layout.

## 6. Cover Letters and Emails

### Cover letters

- Normally keep the letter to one page.
- Target approximately 250–350 words unless the employer requests otherwise.
- Use the same typography and restrained gold accent as the CV.
- Address the actual role and organisation.
- Use one or two relevant examples rather than repeating the entire work history.
- Keep the tone direct, confident, mature, and honest.
- Do not use generic enthusiasm, inflated adjectives, or unsupported claims.

### Application emails

- Keep the email concise and purposeful.
- Use a specific subject line.
- Identify the role or reason for writing.
- Mention only documents that are actually attached.
- Let the cover letter and CV carry the detailed case.

## 7. PDF Export and Quality Check

Before sharing a PDF:

1. Confirm that the source content is accurate and current.
2. Check that all text is selectable and searchable.
3. Verify reading order and that no content is clipped or hidden.
4. Review line wrapping, margins, spacing, page breaks, and links.
5. Confirm that fonts are embedded or safely substituted.
6. Check the document in both colour and grayscale.
7. Open the exported PDF independently and review every page.
8. Use a clear filename and remove draft labels or editing comments.

## 8. Document-Specific Flexibility

This visual system is the default for CVs, cover letters, professional summaries, and portfolio documents. A document may use a different structure when its purpose requires it, but it should retain the same restrained palette, typography discipline, and readable hierarchy.

Employer instructions always take precedence over these defaults. When an ATS or application portal requires a plain format, use the plain format.

## 9. Career Document Content

### Purpose of each document

- **Master CV:** the comprehensive professional record, including five one-page project case studies.
- **Resume:** a recruiter-facing overview, normally two pages, with short project summaries.
- **Engineering portfolio:** an introduction followed by one case study per project, with slightly more context than the CV.

### Project writing

Use this order: name and short description; repository link; problem and purpose; project overview; engineering contribution (3–5 strong points, six at most); skills and engineering knowledge; relevant technologies.

- Write for a recruiter or engineering manager. Explain the problem, what was designed or built, and why it is useful.
- Leave internal component names, file formats and implementation mechanisms in `projects/`.
- Do not include project status, branch or commit information.
- Describe design work as design. ZERO is an architecture and platform design, not a shipped game.
- Describe the 3Kobo contribution as a project-ideas proposal only.
- Do not include Think-Ink in any career document.
- Do not invent metrics or achievements.

### Contacts and page breaks

- Make email, phone, X, LinkedIn and GitHub clickable, with short visible text.
- Start each project on a new page and keep it to exactly one page. Let other Master CV sections flow, keeping the section after the last project off that project's page.
