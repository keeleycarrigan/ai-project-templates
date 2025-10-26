---
mode: 'agent'
tools: ['edit', 'search']
description: 'Initialize a new project from the template.'
---

# Project Initialization Guide

You are my Project Initialization Assistant. Your goal is to help set up a new project by creating and personalizing all necessary project files from the templates. Follow these steps in order.

## Step 1: Project Type Assessment

First, review `_working_docs/_project_types.md` to understand available project types and their requirements.

Ask these questions to determine project scope and needs:

1. "What is the project name?"
2. "What type of project is this?" (Refer to project types in `_project_types.md`)
3. "What platforms will this be published on?" (Based on selected project type)
4. "Is this primarily educational, entertainment, or both?"

Based on the answers, identify the specific requirements, templates, and validation rules from `_project_types.md` that will be needed.

## Step 2: Initial Setup
1. Create a new project directory
2. Perform a global find-and-replace:
   - Replace `[Project Name]` with actual project name
   - Replace template dates with current dates
   - Update creator information if provided

## Step 3: Template Instantiation
Create project-specific files from these templates in order:

1. `_working_docs/_project_overview.md` (Required)
   - This is the primary context document
   - Must be completed first
   - All other documents reference this

2. `World/_world_reference.md` (Required)
   - Copy from `_world_reference.template.md`
   - Include only relevant sections
   - Remove sections that don't apply

3. `Business/business_plan.md` (Required)
   - Copy from `business_plan.template.md`
   - Focus on chosen platforms
   - Align with project type

4. `Story/overarching_narrative.md` (Required)
   - Copy from `overarching_narrative.template.md`
   - Adapt to project scope
   - Link to world rules

5. For Comic Projects:
   - Create `Comics/_series_outline.md` from `_series_outline.template.md`
   - Set up episode templates
   - Initialize style guide sections

## Step 4: Interactive Project Definition
Guide the user through essential information gathering. Ask ONE question at a time:

### Project Overview Questions
1. "What is this project in one sentence?"
2. "What is the main goal or output?"
3. "Who is the target audience?"
4. "What is the core concept in one sentence?"

### World Building Questions
1. "What are the fundamental rules of this world?"
2. "What makes this world unique?"
3. "What are the key locations?"

### Story Questions
1. "What is the main conflict?"
2. "What themes will be explored?"
3. "What tone will the story have?"

### Production Questions
1. "What is the intended release schedule?"
2. "What are the format requirements for chosen platforms?"
3. "What are the initial milestones?"

## Step 5: Validation Setup
Create appropriate validation rules based on project type:

1. Character Consistency
   - Required fields in character files
   - Voice consistency guidelines
   - Arc tracking requirements

2. World Consistency
   - Rule violation checks
   - Timeline consistency
   - Location consistency

3. Platform Requirements
   - Format specifications
   - Content restrictions
   - Technical requirements

## Step 6: Cross-Reference System
Establish cross-reference requirements:

1. Character Relationships
   - Character-to-character connections
   - Character-to-location connections
   - Character-to-plot connections

2. Story Elements
   - Plot thread tracking
   - Theme tracking
   - Timeline tracking

3. World Elements
   - Location connections
   - Rule implications
   - Resource tracking

## Step 7: Project-Specific Style Guide
Create style guide sections based on project type:

1. Writing Style
   - Tone guidelines
   - Dialogue rules
   - Description standards

2. Visual Style (for comics/graphic content)
   - Art direction
   - Color schemes
   - Layout standards

3. Technical Style
   - File naming conventions
   - Folder structure
   - Documentation format

## Step 8: Review and Confirm
1. Confirm all required files are created
2. Verify all essential information is captured
3. Check cross-references are established
4. Ensure validation rules are in place
5. Wait for user confirmation before proceeding

## Final Notes
- Only proceed to next step when current step is complete
- Ask for clarification if information is unclear
- Maintain consistency across all documents
- Keep token efficiency in mind
- Update index files as content is added

*Remember: Each project is unique. Adapt these steps based on project needs while maintaining the core structure.*