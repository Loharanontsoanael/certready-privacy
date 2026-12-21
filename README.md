# CertReady privacy policy

Last updated: 21 December 2026

CertReady is a Forge app for Jira Cloud. It runs on Atlassian's platform, has no server of its own, and calls no service outside Atlassian.

## What CertReady reads

Inside the Jira site where it is installed, and only there:

- the issues of the project you open it in: title, description, labels, priority, status, type, links and assignee;
- the attachments of the submission tickets, to find the Xbox validator log;
- on a submission ticket assigned to CertReady: its reporter and who assigned it, to give the ticket back, and its comments, to find the one CertReady keeps up to date;
- the issue an action names, when you ask the agent about it.

## What CertReady stores

In Forge storage, hosted by Atlassian, for each project:

- the platforms you chose and your submission date;
- the result and date of each certification test, the failed tests and the bug each one opened;
- each rejection estimate: the rule, the three answers, the score and its date;
- the file name, version and date of the newest validator log;
- the bugs the agent already read (issue key and an 8 character fingerprint of the title, not the title) and the doubts it raised (issue key and rule id);
- the keys and ids of the sample tickets it created;
- for each submission ticket it follows: the id and a fingerprint of its comment, and whether it still has the ticket.

It stores no name and no email address. The account id of the person who gets the ticket back is read when needed and never stored.

## What CertReady writes in Jira

Labels and "is blocked by" links on bugs, tickets you ask it to create, one comment on each submission ticket it follows, a mention of the person it gives that ticket back to, and the assignee of that ticket. They are ordinary Jira data and stay in your site.

## What CertReady returns

The CertReady page, the issue panel and Jira's workflow show what it found to the people who can see the project. The Rovo agent and, when an admin turns them on, the MCP tools return issue keys, titles, the text of the bugs it reads and the content of validator logs to the person who asked. What that person's tool does with the answer is up to them.

## Rovo

When you use the CertReady agent, Atlassian Rovo processes your question and the bug reports it reads, under Atlassian's own terms. CertReady uses no other AI service.

## Sharing

CertReady itself sends no data to anyone. It has no analytics, no advertising and no tracking.

## Deleting

"Remove the sample game" deletes the sample tickets, resets this project's test results and build history, and forgets what the agent read in the sample bugs. Uninstalling the app removes its storage on the schedule Atlassian sets for every Forge app.

## Contact

loharanontsoasn@gmail.com
