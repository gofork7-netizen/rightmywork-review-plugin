# RightMyWork review

A second-pass review for a document that RightMyWork, or another editor, has already edited. Claude reads the file, checks the earlier editing against the style guide the document follows, and records each correction as a tracked change with a comment that says why.

## What is in it

- **word-review**: the second-pass review of an edited manuscript. Every correction is a tracked change with a comment.
- **word-devreview**: the developmental review of an academic document. It never edits the text. It places a few margin queries and writes a ranked report.
- **style-** skills: one rule card for each style guide (AMA 11, APA 7, Chicago 18 in three forms, Harvard, IEEE, MHRA, MLA 9, New Oxford, OSCOLA 5, Vancouver). The review reads only the card for the style the document follows.

## The RightMyWork connector

The plugin lists the RightMyWork connector (`https://api.rightmywork.com/mcp`). It asks you to sign in to your RightMyWork account when you connect it. With the connector, Claude can send a document to RightMyWork for editing, and the review then reads the notes about that edit. The review also works on an edited file without the connector.

## Use

Open the edited document in Word, or attach it in the Claude app, and ask for a review.
