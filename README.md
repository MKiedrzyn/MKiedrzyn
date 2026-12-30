# Hi, I'm Michał 👋

**QA Automation Engineer · Playwright & TypeScript · Web, mobile and API testing**

[LinkedIn](https://www.linkedin.com/in/michal-kiedrzyn/) · [Email](mailto:michal.kiedrzyn@gmail.com) · Poland

I've been testing web and mobile apps for over six years. I maintain around **400 Playwright tests** across several projects. I also write small tools for my team. About 20 colleagues use my Chrome extension.

## Selected projects

| Project | Description |
| --- | --- |
| [Chrome extension](https://github.com/MKiedrzyn/Cookie-SessionStorage-Adder) | We use it to set cookies and session storage values without typing them into DevTools every time. |
| [API tests in Postman](https://github.com/MKiedrzyn/postman-project) | A Reqres collection showing how I organize requests, use environment variables and check responses. |
| [Android testing scripts](https://github.com/MKiedrzyn/adb-scripts) | Windows scripts that use ADB to capture screenshots and screen recordings for bug reports. |
| [CatClicker](https://github.com/MKiedrzyn/CatClicker) | An Android app I built to practice mobile testing. Follow the [test plan](https://github.com/MKiedrzyn/CatClicker/blob/master/tests/manual/test-plan.md), [test cases](https://github.com/MKiedrzyn/CatClicker/blob/master/tests/manual/test-cases.md), [checklist](https://github.com/MKiedrzyn/CatClicker/blob/master/tests/manual/checklist.md) and [bug reports](https://github.com/MKiedrzyn/CatClicker/blob/master/tests/manual/bug-reports.md). |

## How I test

I usually start with login and payments. If an order still shows as unpaid after checkout, I check the API response and the database to see where the status is wrong.

Once the bug is fixed, I repeat the steps from the bug report. In this example, I'd add an API test for the payment status and an end-to-end test for what the customer sees on the order page.

I set up Playwright and Cypress projects from scratch, use page objects, fixtures and helpers, and update CI pipelines to run the tests.

## How I use AI

I ask AI agents to spot unclear acceptance criteria and suggest cases I might have missed. I also use them to test in a browser and the iOS simulator. I check the results myself before reporting a bug.

AI helps me draft bug reports and write regression tests. I review the tests and have also helped design a way to use AI to fix issues in pull requests.

## Tools I use

| Area | Tools |
| --- | --- |
| Automation | Playwright, TypeScript, Cypress, JavaScript |
| API and data | Postman, Newman, SQL, SQLite, TablePlus |
| Mobile | Android Studio, Xcode, ADB, simctl, scrcpy |
| Debugging | Chrome DevTools, Charles Proxy |
| Version control and CI | Git, GitHub Actions, GitLab CI |
| AI-assisted testing | Claude Code, ChatGPT, Cursor |
| Test and issue tracking | Jira, Linear, Qase, TestRail, Xray |
