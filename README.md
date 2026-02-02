# Markdown to Google Docs Converter

This project converts markdown meeting notes into a fully formatted Google Doc
using the Google Docs API and runs entirely in Google Colab.

## Features
- Google Docs API integration
- Heading 1/2/3 mapping
- Nested bullet points
- Markdown checkboxes converted to Google Docs checkboxes
- Styled @mentions
- Distinct footer formatting

## Requirements
- Google account
- Google Colab

## How to Run
1. Open the notebook in Google Colab
2. Run cells from top to bottom
3. Authenticate with Google when prompted
4. Click the generated Google Doc link

## Dependencies
- google-api-python-client
- google-auth
- google-auth-httplib2
- google-auth-oauthlib
