# Technical Guide for Contributors

This document provides practical instructions for how to create and submit your contribution to the Chess Experience Discovery System.

## Creating Your Question Document

### Option 1: Using a Text Editor
1. Open your preferred text editor (Notepad, VS Code, etc.)
2. Copy the contents of 01_system/question_template.md as your starting point
3. Save the file with the format: XXX_descriptive_title.md
   - Replace XXX with the next sequential number (e.g., if the last question is 003, use 004)
   - Use underscores between words in your title
   - Example: 004_emotional_engagement_in_chess.md

### Option 2: Using Online Tools
1. Open the question_template.md file in this repository
2. Copy its entire contents
3. Create a new file in the 03_questions directory
4. Paste the template content and fill it out
5. Use the correct naming convention as described above

## Updating Tracking Documents

After creating your question document, you'll need to update several tracking files:

### Update question_index.md
1. Open 02_discovery_map/question_index.md
2. Add a new row to the "Questions by Number" table with your question information
3. Add your question to the appropriate section of the Question Evolution Map
4. If you've created a new domain, add a new section for it

### Update question_evolution_map.md
1. Open 02_discovery_map/question_evolution_map.md
2. Add your question to the Visual Question Map in the appropriate place
3. If your question is a Level 2 or deeper question, place it under the relevant parent question
4. If your question is a new Level 1 question, add it as a new main branch

### Update exploration_status.md
1. Open 02_discovery_map/exploration_status.md
2. Update the "Coverage Overview" table with your contribution
3. Add your question to the "Recently Explored" list
4. Adjust the "Priority Gaps" section based on what has now been covered

### Update next_steps.md
1. Open 05_next_contribution/next_steps.md
2. Replace the priority areas with new suggestions based on your contribution
3. Consider what logical next questions would follow from yours
4. Explain why these new areas matter

### Update patterns.md (if relevant)
1. Open 04_insights/patterns.md
2. If your question relates to existing patterns, add observations about your question
3. If your question suggests new patterns, add them to the document

## Checking Your Work

Before finalizing your contribution:

1. **Verify Filenames**: Ensure your question file follows the numbering sequence and naming convention
2. **Check Consistency**: Make sure all tracking documents reference your question consistently
3. **Validate Links**: If you've included links between documents, verify they work correctly
4. **Review Formatting**: Ensure your Markdown formatting is correct and readable
5. **Self-Check**: Go through the contribution_checklist.md as a final verification

## System Integrity Check

To ensure the system remains consistent for future contributors:

1. **Question Sequence**: Verify that question numbers form an unbroken sequence (001, 002, 003...)
2. **Document Alignment**: Confirm all tracking documents show the same set of questions
3. **Map Accuracy**: Check that the question evolution map accurately reflects all questions
4. **Next Steps Relevance**: Ensure next_steps.md reflects the current state after your contribution

If you find any inconsistencies in the system, please fix them as part of your contribution.