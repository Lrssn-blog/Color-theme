# LaTeX editing guides

Each group uses the [operator handover template](../templates/corporate/client-delivery/handover-guide-operator-handover.tex) to explain how to customise its documents.
Start with the guide for the directory containing the template you want to edit.
Use the PDF bookmarks to open the walkthrough for a specific template.
Each walkthrough identifies the editable fields, shows an exact source substitution and explains what else to update or check before issuing the document.

| Template group | Guide source |
| --- | --- |
| CVs, papers, slides and studio templates | [General editing guide](./general.tex) |
| Brand identity | [Editing guide](./brand-identity.tex) |
| Client delivery | [Editing guide](./client-delivery.tex) |
| Company profile | [Editing guide](./company-profile.tex) |
| Design and production | [Editing guide](./design-and-production.tex) |
| Finance and administration | [Editing guide](./finance-and-administration.tex) |
| Internal communication | [Editing guide](./internal-communication.tex) |
| People and operations | [Editing guide](./people-and-operations.tex) |
| Press and events | [Editing guide](./press-and-events.tex) |
| Sales | [Editing guide](./sales.tex) |

To rebuild an individual guide from the repository root, use its file name in this command:

```bash
cd latex/guides
latexmk -lualatex general.tex
```
