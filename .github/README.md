# Junior Doctor Notes

Clinical notes maintained by a junior doctor in Australia, with a focus on acute and critical care: emergency, intensive care and anaesthetics. The notes are written in markdown in an [Obsidian](https://obsidian.md/) vault and published as a website.

**Read them at [juniordoctornotes.com](https://juniordoctornotes.com)**: links, embeds, diagrams and search all work there, whereas many of them don't render on GitHub.

## What's in here

| Folder | Contents |
| --- | --- |
| `00 Reference` | Admin and practical reference for junior doctors: training, handover, paperwork |
| `01 Disciplines` | Topic notes by specialty, from Anaesthetics to Respiratory |
| `02 Rotations` | Rotation pages that collect the notes relevant to each term |
| `03 Medications` | Commonly prescribed medications, grouped by specialty |
| `04 Research Appraisals` | Critical appraisals of individual papers |
| `05 CICM Study/Primary` | CICM First Part study notes, arranged by syllabus section |
| `06 Presentations` | Teaching presentations |
| `attachments` | Images, TikZ figure sources (`attachments/figures`) and interactive HTML |
| `tex` | Chemical structure drawings (chemfig) |

Good starting points on the site: [Advanced Life Support](https://juniordoctornotes.com/01-Disciplines/Clinical/Emergencies/Advanced-Life-Support), [Shock](https://juniordoctornotes.com/01-Disciplines/Clinical/Emergencies/Shock), [Mechanical Ventilation](https://juniordoctornotes.com/01-Disciplines/Anaesthetics/Topics/Mechanical-Ventilation) and the [Intern Reference](https://juniordoctornotes.com/00-Reference/Junior-Doctor/Intern-Reference).

## How it's built

- Notes are written in Obsidian and Doom Emacs (with [obsidian.el](https://github.com/licht1stein/obsidian.el)), synced between devices with [Syncthing](https://syncthing.net/) and pushed here by obsidian-git.
- Lists of related notes are generated with Dataview and [Dataview Serializer](https://github.com/dsebastien/obsidian-dataview-serializer), so they show up as plain markdown on the site.
- The website is built with [Quartz](https://quartz.jzhao.xyz/). The site's own code lives in [A-junior-doctor-s-notes](https://github.com/Sabicool/A-junior-doctor-s-notes), a fork of Quartz with a custom design and extra components, including slide decks generated from notes that have `slides: true` in their front matter.
- Figures are drawn in TikZ with a shared style file, `attachments/figures/cicm-figure.sty`.

More about the setup is on the site's [About](https://juniordoctornotes.com/About) page.

## Corrections

If something is wrong, out of date or shouldn't be here, please [open an issue](https://github.com/Sabicool/Medicine/issues).

## Disclaimer

This information is for educational purposes only and should not be construed as medical advice. While I strive for accuracy, I make no guarantees regarding the completeness or reliability of the content. I do not claim copyright for any images included unless explicitly stated.

## Licence

- **Notes and figures:** [CC BY 4.0](../LICENSE). Share and adapt them, including commercially, with credit to Sabiqul Hoque and a link back to the site. Images I don't own are excluded.
- **Code** (the scripts in `tex/`, `cicm-figure.sty` and the interactive HTML in `attachments/`): [AGPL-3.0](../LICENSE-CODE).
