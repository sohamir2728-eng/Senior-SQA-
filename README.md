# Senior SQA Engineer - Automation Tests

## Overview
This folder contains automated test scripts for the Login flow and AI Agent features. 
The tests are written using **Playwright with TypeScript**.

## Prerequisites
- Node.js (v16 or later)
- npm or yarn package manager

## Setup Instructions
1. Clone the project repository or download the test folder.
2. Navigate to the `automation` folder in terminal/command prompt.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Run the tests:
   ```bash
   npx playwright test
   ```

## Test Scenarios Automated
- **Login Flow:**
  - Valid login redirects to dashboard
  - Invalid login shows error message
  - Account locks after 3 invalid attempts

- **AI Agent Chat:**
  - Chat page loads successfully
  - User can enter input and send a message
  - Chat history is displayed with timestamps

## Notes
- ReCaptcha is assumed to be bypassed/handled manually for demo purposes.
- The scripts are designed to be easily extendable for new test cases.

## Reporting
After execution, Playwright generates an HTML report. 
To view it, run:
```bash
npx playwright show-report
```