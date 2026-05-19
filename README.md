# JobFlow

Workflow automation for collecting, filtering and organizing job opportunities from multiple sources.

## Overview

JobFlow is an automation workflow built with n8n for aggregating and processing QA-related job opportunities.

The workflow collects vacancies from multiple sources, filters relevant positions, removes duplicates and sends structured notifications to Telegram while storing data in Google Sheets.

## Features

- Collects vacancies from multiple job sources
- Filters QA / Senior QA / QA Lead positions
- Removes duplicate вакансии
- Sends Telegram notifications
- Stores structured data in Google Sheets
- Supports workflow automation and API integrations
- Built with low-code automation approach

## Tech Stack

- n8n
- REST APIs
- Telegram Bot API
- Google Sheets API
- JavaScript
- JSON workflows

## Workflow

1. Collect job opportunities from APIs and sources
2. Normalize and process vacancy data
3. Filter relevant QA positions
4. Remove duplicates
5. Send notifications to Telegram
6. Store results in Google Sheets

## Notes

This repository contains a public and sanitized version of the workflow.

All credentials, tokens, personal data and private integrations were removed for security purposes.
