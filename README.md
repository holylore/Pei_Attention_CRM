# Pei Attention CRM

## Introduction

Pei Attention CRM is a simple way for a tutor to keep track of her students and her lessons. She sends a short message from her phone, such as a new student's details or a note about a class she just taught. The message is saved to her Notion workspace, so her records stay up to date without her opening the app and searching for the right page.

It is built for online tutors who teach many students in a short time and have little time between lessons to do paperwork. No technical skills are needed to use it. If you can send a text message on Telegram, you can use it.

## Why I built it and the benefits

My girlfriend started teaching Mandarin online on Preply. Like most side businesses, the start was hard. The biggest problem was keeping records up to date. She teaches back-to-back lessons with only 5 to 10 minutes between them, which is not enough time to open Notion, find the right field, and type a note. Lesson notes were often delayed or skipped.

I built her a workflow she can use from her phone. Logging a lesson now takes about 10 seconds instead of about 3 minutes (her estimate). Over a month with dozens of lessons, that is a meaningful amount of time back.

The biggest benefit, she told me, is not the time saved. It is that using Telegram makes the whole process feel simple and friendly, so staying organized is easy. She does not have to think about the system. She just sends a message.

## How it works

![Workflow](Pei%20Attention%20Images/workflow.png)

**To add a new student**, send one message starting with `add:`, with all the details in one line, separated by commas:

`add: Name, Level, $Price, Classes per month, Class length, Platform`

Example: `add: Maria, Beginner, $20, 8, 50 mins, Preply`

Save all the meaningful information about the student in this one message. The bot stores it in Notion.

**To log a lesson**, send a message starting with `log:`:

`log: Name, lesson topic, notes (optional)`

Example: `log: Maria, past tense practice, she struggled with irregular verbs`

*(there are NO irregular verbs in Mandarin, it is just an example)*

![Lessons table](Pei%20Attention%20Images/lessons.png)

Each message gets a reply. If it worked, the reply confirms what was saved. If it did not, the reply says why, and nothing is saved.

**Tip:** Voice notes work too. Speak the same format, and the bot turns it into text.

## A few things to know

- Write prices with the `$` sign. A number without it is read as classes per month.
- Student names must match exactly, so check the spelling of a name you have already added.
- Levels can be Beginner, Intermediate, Advanced, Intermediate-Advanced, Kid, or A1 to C2.

## Notion: the tutor's record

Notion is where everything lands. The bot does not replace it. It fills it.

Each student has a page with their details: level, price, monthly classes, class length, and platform. Each lesson is saved as its own entry and linked to that student, so every student's page shows their full lesson history.

![Main CRM](Pei%20Attention%20Images/mainCRM.png)

The tutor uses Notion to:
- **Look back at past lessons** before a class, so she can see what was covered and plan what comes next.
- **Track income across months**, with each lesson linked to the student who took it.
- **Change prices when needed.** A price history table records what each student pays and from which date, so price changes are kept in one place.
- **Estimate future income** from the records she already has. Estimates are informal. No specific KPI has been calculated in the workflow.

![Income tracker](Pei%20Attention%20Images/income.png)

## Stack

- **n8n (hosted via Docker):** runs the workflow. It connects the Telegram messages to Notion and the AI tool.
- **Telegram:** the place where the tutor sends messages and receives confirmations.
- **Gemini API:** turns voice notes into text.
- **Notion:** the tutor's records: students, lessons, prices, and income.

## Limitations

Pei Attention CRM runs on a fully free tier. Every feature works as planned, with no compromises in what it does. The trade-off is in how reliably it runs, not in what it can do.

Everything is hosted on my laptop. If the laptop sleeps, no work gets done until it wakes up. The tunnel that connects Telegram to the laptop is also a free service, so it can break. The Gemini API is also not always reliable, because free tier limits can cause voice notes to fail when the quota runs out.

These are conscious decisions, made for our situation. They are not oversights. They can be fixed by upgrading to paid tools:

- **Paid speech-to-text API keys** for more reliable voice note transcription.
- **A VPS (a server rented online)** to run the workflow 24/7, without relying on a laptop.
- **A paid tunnel plan with Cloudflare or ngrok**, for a stable connection that does not change address.

Other limitations:

- **Names must match exactly.** If the name in a message is spelled differently from the name in Notion, the lesson is not saved, and the bot says so. This prevents a lesson from going to the wrong student.
- **Two students with the same name** would be treated as one. Give students different names.
- **Voice notes are not always perfect.** Background noise, fast speech, or mixing two languages can produce a wrong word. Check the confirmation message.
- **Notion errors are retried, but not always resolved.** If a save still fails after retries, the bot does not confirm it, so check the reply.

---

Download the workflow: [PeiAttention_CRM.json](PeiAttention_CRM.json)
