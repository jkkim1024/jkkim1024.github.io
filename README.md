# Junkyu Kim, Ph.D. — Personal Academic Portfolio

Personal academic portfolio of Junkyu Kim, researcher at RIST.

Website: https://jkkim1024.github.io/

- Research interests and philosophy
- Education and career
- Publications, scholarly profiles, and a downloadable academic CV
- Personal research agenda
- Technical Notes archive

Built with plain HTML, CSS, and a small mobile navigation enhancement. No build step is required.

## Maintaining the portfolio

- Keep the research identity and public academic records in `index.html` consistent with `assets/Junkyu_Kim_CV.pdf`.
- When updating the CV, verify the two PDF links on the home page and About section, and update their revision query and the visible update date.
- Add only information cleared for public release; keep private technical notes and institutional project details out of this public repository.
- After changing public content, update `sitemap.xml` and the profile page's `dateModified` metadata as appropriate.

## Updating Technical Notes

For a new publicly released personal technical note, add the PDF under `technical-notes/` and replace the empty-state message or append a new entry in the Technical Notes section of `index.html`. Include the document number, title, release date, and PDF link; provide a DOI link if available. Peer-reviewed journal articles belong in Publications, not the personal-note archive.

The prior Apollo template and its MIT license remain in the repository; its original README and previous website are preserved in Git history. This is a personal academic site, not an institutional website.
