# Hi, I'm Michał 👋

**QA Automation Engineer · Playwright & TypeScript · Web, mobile and API testing**

[LinkedIn](https://www.linkedin.com/in/michal-kiedrzyn/) · [Email](mailto:michal.kiedrzyn@gmail.com) · Poland

I’ve spent 6+ years testing web and mobile applications. Across commercial projects, I maintain around **400 automated Playwright tests**. I also build tools for the people who run those tests, including a Chrome extension used by around 20 colleagues.

## Selected projects

| Project | What you can explore |
| --- | --- |
| [Chrome extension](https://github.com/MKiedrzyn/Cookie-SessionStorage-Adder) | I built this extension so teammates could apply predefined cookies and session storage values without editing them by hand in DevTools. |
| [API tests in Postman](https://github.com/MKiedrzyn/postman-project) | A Reqres collection showing how I organize requests, use environment variables and check responses. |
| [Android testing scripts](https://github.com/MKiedrzyn/adb-scripts) | Windows scripts that use ADB to capture screenshots and screen recordings for bug reports. |
| [CatClicker](https://github.com/MKiedrzyn/CatClicker) | An Android app I built to practice mobile testing. Follow the [test plan](https://github.com/MKiedrzyn/CatClicker/blob/master/tests/manual/test-plan.md), [test cases](https://github.com/MKiedrzyn/CatClicker/blob/master/tests/manual/test-cases.md), [checklist](https://github.com/MKiedrzyn/CatClicker/blob/master/tests/manual/checklist.md) and [bug reports](https://github.com/MKiedrzyn/CatClicker/blob/master/tests/manual/bug-reports.md). |

## How I test

I start with the flows where a failure would hurt users most, such as signing in or completing a payment. When a flow breaks, I compare what I see in the UI with the API response and the stored data to narrow down the cause.

After a fix, I reproduce the original steps and choose where to add regression coverage. For example, I’d check a payment status rule through the API and use an end-to-end test to confirm that the customer sees the correct order status.

I build Playwright and Cypress frameworks from scratch, using page objects, fixtures and helpers to keep setup separate from the behavior under test. I also adapt CI pipelines to run these checks.

## How I work with AI agents

- **Before testing** — I use agents to flag ambiguous acceptance criteria and suggest edge cases. I review the scenarios and prioritize them by risk.
- **During exploration** — I guide agents through browser and iOS simulator sessions, then verify their findings against the requirements.
- **After a failure** — I use the evidence to draft reproducible bug reports and review the regression tests agents propose. I’ve also helped design a workflow for AI-assisted fixes in pull requests.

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
