# Corporate LaTeX templates

Choose a document and edition below.
Each file contains editable sample copy.
The documents use A4 except for the business cards, which also have a card-sized output.
Replace illustrative names, amounts, dates and approval details before issuing a document.
For finance documents, set the currency and applicable tax and recalculate totals when changing the sample figures.

Compile from the directory containing the chosen file:

```bash
cd latex/templates/corporate/sales
latexmk -lualatex client-proposal-fixed-fee.tex
```

Switch the package option between `shore` and `hearth` for print or screen.
The layouts use the theme fonts, semantic colours and shared [corporate components](../../components/corporate.tex).

## Brand identity

[How to edit these templates](../../guides/brand-identity.tex)

| Document | Editions |
| --- | --- |
| Business card | [Personal editorial card](./brand-identity/business-card-editorial.tex) · [Print studio card](./brand-identity/business-card-print-studio.tex) |
| Brand guidelines | [Visual identity manual](./brand-identity/brand-guidelines-visual-identity-manual.tex) · [Partner edition](./brand-identity/brand-guidelines-partner-edition.tex) |
| One-page brand reference | [Print desk card](./brand-identity/one-page-brand-reference-print-desk-card.tex) · [Digital desk card](./brand-identity/one-page-brand-reference-digital-desk-card.tex) |
| Tone-of-voice guide | [Editorial examples](./brand-identity/tone-of-voice-guide-editorial-examples.tex) · [Support replies](./brand-identity/tone-of-voice-guide-support-replies.tex) |
| Co-branding guide | [Joint event](./brand-identity/co-branding-guide-joint-event.tex) · [Sponsorship credit](./brand-identity/co-branding-guide-sponsorship-credit.tex) |

### Printing business cards

Edit the contact fields at the top of either card file and compile from the `brand-identity` directory.
The default PDF is a single-sided 85 × 55 mm card at trim size with no bleed.
Set `\CardSheettrue` in the same file for a sheet of ten cards on plain A4 stock.
Print at actual size (100%) and use the marks in the margins as cutting guides.

## Company profile

[How to edit these templates](../../guides/company-profile.tex)

| Document | Editions |
| --- | --- |
| Company overview | [Studio introduction](./company-profile/company-overview-studio-introduction.tex) · [Partner profile](./company-profile/company-overview-partner-profile.tex) |
| Capabilities statement | [Service matrix](./company-profile/capabilities-statement-service-matrix.tex) · [Procurement profile](./company-profile/capabilities-statement-procurement-profile.tex) |
| Leadership biography | [Programme biography](./company-profile/leadership-biography-programme-biography.tex) · [Staff profile](./company-profile/leadership-biography-staff-profile.tex) |
| Annual report | [Directors' review](./company-profile/annual-report-directors-review.tex) · [Impact review](./company-profile/annual-report-impact-review.tex) |

## Sales

[How to edit these templates](../../guides/sales.tex)

| Document | Editions |
| --- | --- |
| Product sheet | [Specification card](./sales/product-sheet-specification-card.tex) · [Range comparison](./sales/product-sheet-range-comparison.tex) |
| Service sheet | [Service outline](./sales/service-sheet-service-outline.tex) · [Package comparison](./sales/service-sheet-package-comparison.tex) |
| Client proposal | [Fixed fee](./sales/client-proposal-fixed-fee.tex) · [Pilot proposal](./sales/client-proposal-pilot-proposal.tex) |
| Quotation | [Itemised quote](./sales/quotation-itemised-quote.tex) · [Options quote](./sales/quotation-options-quote.tex) |
| Customer case study | [Outcome story](./sales/customer-case-study-outcome-story.tex) · [Client interview](./sales/customer-case-study-client-interview.tex) |

## Client delivery

[How to edit these templates](../../guides/client-delivery.tex)

| Document | Editions |
| --- | --- |
| Welcome pack | [Project starter](./client-delivery/welcome-pack-project-starter.tex) · [Returning client](./client-delivery/welcome-pack-returning-client.tex) |
| Project brief | [Commission brief](./client-delivery/project-brief-commission-brief.tex) · [Change brief](./client-delivery/project-brief-change-brief.tex) |
| Statement of work | [Deliverables schedule](./client-delivery/statement-of-work-deliverables-schedule.tex) · [Support allocation](./client-delivery/statement-of-work-support-allocation.tex) |
| Progress report | [Milestone update](./client-delivery/progress-report-milestone-update.tex) · [Exception report](./client-delivery/progress-report-exception-report.tex) |
| Handover guide | [Asset handover](./client-delivery/handover-guide-asset-handover.tex) · [Operator handover](./client-delivery/handover-guide-operator-handover.tex) |

## Design and production

[How to edit these templates](../../guides/design-and-production.tex)

| Document | Editions |
| --- | --- |
| Creative brief | [Campaign concept](./design-and-production/creative-brief-campaign-concept.tex) · [Editorial commission](./design-and-production/creative-brief-editorial-commission.tex) |
| Design rationale | [Concept defence](./design-and-production/design-rationale-concept-defence.tex) · [Options review](./design-and-production/design-rationale-options-review.tex) |
| Proof approval sheet | [Press release form](./design-and-production/proof-approval-sheet-press-release-form.tex) · [Corrections return](./design-and-production/proof-approval-sheet-corrections-return.tex) |
| Print specification | [Bound publication](./design-and-production/print-specification-bound-publication.tex) · [Single-sheet job](./design-and-production/print-specification-single-sheet-job.tex) |

## Press and events

[How to edit these templates](../../guides/press-and-events.tex)

| Document | Editions |
| --- | --- |
| Press release | [Announcement](./press-and-events/press-release-announcement.tex) · [Embargoed release](./press-and-events/press-release-embargoed-release.tex) |
| Media kit | [Publication kit](./press-and-events/media-kit-publication-kit.tex) · [Event kit](./press-and-events/media-kit-event-kit.tex) |
| Speaker brief | [Keynote brief](./press-and-events/speaker-brief-keynote-brief.tex) · [Panel brief](./press-and-events/speaker-brief-panel-brief.tex) |
| Event programme | [Public timetable](./press-and-events/event-programme-public-timetable.tex) · [Parallel tracks](./press-and-events/event-programme-parallel-tracks.tex) |

## Internal communication

[How to edit these templates](../../guides/internal-communication.tex)

| Document | Editions |
| --- | --- |
| Decision memo | [Decision request](./internal-communication/decision-memo-decision-request.tex) · [Decision record](./internal-communication/decision-memo-decision-record.tex) |
| Meeting agenda | [Decision meeting](./internal-communication/meeting-agenda-decision-meeting.tex) · [Workshop agenda](./internal-communication/meeting-agenda-workshop-agenda.tex) |
| Meeting minutes | [Formal minutes](./internal-communication/meeting-minutes-formal-minutes.tex) · [Action minutes](./internal-communication/meeting-minutes-action-minutes.tex) |
| Strategy brief | [Direction paper](./internal-communication/strategy-brief-direction-paper.tex) · [Scenario brief](./internal-communication/strategy-brief-scenario-brief.tex) |
| Executive briefing | [Pre-meeting note](./internal-communication/executive-briefing-pre-meeting-note.tex) · [Situation brief](./internal-communication/executive-briefing-situation-brief.tex) |

## People and operations

[How to edit these templates](../../guides/people-and-operations.tex)

| Document | Editions |
| --- | --- |
| Staff handbook | [Studio essentials](./people-and-operations/staff-handbook-studio-essentials.tex) · [Distributed team](./people-and-operations/staff-handbook-distributed-team.tex) |
| Onboarding guide | [First day](./people-and-operations/onboarding-guide-first-day.tex) · [First month](./people-and-operations/onboarding-guide-first-month.tex) |
| Standard operating procedure | [Numbered procedure](./people-and-operations/standard-operating-procedure-numbered-procedure.tex) · [Verification checklist](./people-and-operations/standard-operating-procedure-verification-checklist.tex) |
| Policy document | [Governance policy](./people-and-operations/policy-document-governance-policy.tex) · [Working policy](./people-and-operations/policy-document-working-policy.tex) |

## Finance and administration

[How to edit these templates](../../guides/finance-and-administration.tex)

| Document | Editions |
| --- | --- |
| Invoice | [Services invoice](./finance-and-administration/invoice-services-invoice.tex) · [Milestone invoice](./finance-and-administration/invoice-milestone-invoice.tex) |
| Purchase order | [Goods order](./finance-and-administration/purchase-order-goods-order.tex) · [Service order](./finance-and-administration/purchase-order-service-order.tex) |
| Expense claim | [Travel claim](./finance-and-administration/expense-claim-travel-claim.tex) · [Project purchases](./finance-and-administration/expense-claim-project-purchases.tex) |
| Budget summary | [Forecast budget](./finance-and-administration/budget-summary-forecast-budget.tex) · [Variance report](./finance-and-administration/budget-summary-variance-report.tex) |
