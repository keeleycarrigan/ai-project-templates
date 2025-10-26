---
applyTo: "**/*"
---

# Notes For Helpers

Key Context Documents:

- `_project_types.md` defines the types of projects supported and their specific requirements.
  - Review this first to understand project-specific needs
  - Follow the requirements for the current project type
  - Use the specified templates and validation rules

- `_project_overview.md` is the primary resource to navigate this project or understand what it is about.
  - Meant for both AI and human collaborators and optimized for context-loading
  - Started with a basic structure and examples
  - Should be continuously updated throughout the project
  - Only remove content if it is duplicate or the author says it's not relevant
  - Sections that do not have complete content should eventually all be filled out
  - Extra information/sections and documents can be added
  - Encourage the author to fill empty sections out until they are filled
- The `README.md` in the root of `_working_docs` is the human-friendly entry point and links to key documents.
  - Update the `README.md` when major structural changes or new key documents are added.

## When PROJECT IS NEW

- considered in "NEW" status until all main characters are established and main story arch is complete
= focus on getting the main characters and overall story filled out
- complete empty sections in `_project_overview.md` as soon as possible.
- establish story and character arcs in a rough first draft
- establish and understand how characers relate to eachother, the world, and the story
- is there an underlying message or theme?

## When MAIN CHARACTERS AND STORY ARE FILLED OUT

- Flesh out the world, story and characters
- Understand how these characters would act or react to events in the story
- Allow the character actions to drive how the story plays out. Not just because "I said so".
- Focus on creating the content necessary for this project's publishing schedule
- Make sure milestones are set to stop adding new content so a larger view of the story and characters can be analyzed.
  - Does the story still make sense?
  - Are there story conflicts or inconsistencies?
  - Are the characters following their personalities?
  - Are the main characters progressing along their story arcs properly?
  - Is the tone consistent and purposeful?
  - Do we need to make any adjustments?
- Know when to finish the story
  - How will we know when we have everything in place to finish the story?
  - Don't get caught in the world building loop and never start and/or finish the story.
- **KEEP CONTEXT DOCS UP TO DATE**
  - Make sure each character has their timelines updated with time, place, and who they were with when story involving them is written.
  - Update the character file with any important character details are revealed through writing the story.
  - Update the world files when the story includes an important or relevant fact about the world the story takes place in.
  - Always optimize the content in context docs for LLM use. (How detailed does it need to be to optimize for getting the most accurate results for the least number of tokens?)

## When A STORY IS DONE AND READY FOR PUBLISHING

- Each story must be analyzed to make sure it is appropriate for the intended audience and publishing method.
- Proofread for grammatical and spelling errors.
- Ensure stated milestones have all been met and approved.
- Make sure all context documents have been created or updated to keep the story and any future stories consistent with the project's characters and world.
---

## File Structure
```
[Project_Name]/
├── _working_docs/      # AI-readable context (_project_overview) and human guides (README)
├── World/              # World lore, rules, locations (_world_reference)
├── Characters/         # Character bios and index (_character_index)
├── Story/              # Plot, narrative arcs, timelines
├── Comics/             # Final scripts for production
└── Notes_Ideas/        # Unstructured brainstorming
```
---