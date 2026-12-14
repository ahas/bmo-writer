# bmo-writer

Writes documents in a company's own format (first: PowerPoint) for BMO's owner, as a platform service.

- **References to skills:** reference documents are taken in and analysed into a named, versioned writing skill (layout, fonts, colours, tables and their density, diagrams, cover, wording) with a reviewer checklist.
- **Writer and reviewer loop:** a writer agent is given only the skills the document needs; a separate reviewer agent judges the result against the same skills' checklist and sends it back until it passes.
- Runs its agents on the platform's own sessions, the way bmo-research does, and is called from chat by BMO.
