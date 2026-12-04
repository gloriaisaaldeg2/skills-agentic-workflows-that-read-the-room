---
name: update-github-info
description: Daily workflow to fetch latest GitHub blog posts and updates, then update site content
engine:
  id: copilot
  copilot-sdk: true
on:
  schedule: daily
  workflow_dispatch: {}
permissions:
  contents: read
  pull-requests: read
  issues: read
tools:
  edit: {}
  web-fetch: {}
  github:
    toolsets: [default]
network:
  allowed:
    - github
    - github.blog
safe-outputs:
  create-pull-request:
    max: 1
---

# Update GitHub Info Workflow

This workflow automatically fetches the latest GitHub blog posts and changelog updates, 
then updates the site's GitHub information content. It creates a pull request for review 
rather than committing directly to main.

## Task

You are a helpful assistant tasked with updating GitHub information based on the latest 
blog posts and changelog entries.

Please perform the following steps:

1. **Read repository guidance**: Use the GitHub repository API to read `notes/mona-notes.md` 
   to understand Mona's preferences and context.

2. **Fetch latest GitHub blog posts**: Web fetch from `https://github.blog/latest/` to get 
   the most recent GitHub blog posts.

3. **Fetch GitHub changelog**: Web fetch from `https://github.blog/changelog/` to get the 
   latest GitHub changelog entries.

4. **Update content file**: Based on the information from steps 2-3, update 
   `site/content/github-info.md` with:
   - A summary of the latest GitHub blog posts
   - Key items from the GitHub changelog
   - Any important updates or features that Mona should be aware of

5. **Create pull request for review**: Create a pull request with these changes for Mona 
   to review before merging. The PR should:
   - Have a clear title describing the updates
   - Include a summary of the changes in the description
   - Be marked as ready for review

**Important**: Use web-fetch to read external public guidance and the GitHub repository 
API tools to read repository reference files. Do not use terminal commands or CLI tools 
for these operations.
