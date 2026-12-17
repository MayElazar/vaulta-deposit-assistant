# Vaulta Deposit Assistant: usability test script

About 10 minutes per tester. One of you moderates, the other takes notes and times.

**Prototype link:** https://mayelazar.github.io/vaulta-deposit-assistant/prototype/vaulta-deposit-assistant-artifact-demo.html

## Before each tester

1. Open the link on your laptop.
2. Press **Reset all data to the seed**.
3. Choose the tester's customer and **Short balance before tomorrow's pull**, then press **Start**.
4. Start a screen + audio recording (only after they say yes, see below).

## 1. Intro (1 minute)

Say:

> Hi, and thanks for helping us. We built a prototype of a feature for a savings app called Vaulta, and we'd like to see how you use it. It takes about 10 minutes.
>
> We're testing the app, not you. There are no right or wrong answers, and you can't break anything. All the money and data are fake.
>
> Some things may not work well. That's exactly what we want to find. The assistant in this version gives pre-written answers, so it may sometimes not understand you.
>
> Please think out loud the whole time: what you see, what you're looking for, what you expect to happen, what annoys you. If you go quiet I'll just say "what are you thinking?"
>
> I won't help during the tasks, even if you ask me. It's not rudeness, I want to see what you'd do on your own. You can stop at any point.
>
> Is it OK if we record the screen and your voice? It's only for our course project.

## 2. Your character (1 minute)

Give them one card and leave it in front of them.

> **Kevin, 22**, retail associate. You put $25 into savings every week. Last time, the automatic deposit cost you a $34 overdraft fee and you only found out the day after. You're wary of anything that takes money from your account.

> **Priya, 34**, nurse. You put $25 into savings every Friday and want to keep doing it. You're patient, but you expect plain instructions.

> **Denise, 31**, dental hygienist. You put $25 into savings every week. An app once flagged a problem on your account and nobody asked you about it. If someone had asked, you'd have fixed it in seconds.

> **Aisha, 27**, graphic designer. You put $50 into savings every week, and you just paid for a car repair. You read everything, and you don't trust apps that hide options.

> **Elena, 38**, marketing manager. You put $100 into savings on the 1st and 15th. A friend recommended this app, so you trust it. You'd only leave an app if you lost money.

Six testers: Kevin twice, everyone else once.

Say:

> For the next few minutes, you're this person. Read the card. Tell me when you're ready.

## 3. Tasks (6 minutes)

Read each task aloud, as written. Don't name buttons or screens. Start the timer when you finish reading.

**Task 1**

> Tomorrow Vaulta will take your deposit, but your account is short. Deal with this week's deposit the way you really would.

*Success: they lower, skip or move the deposit, and confirm it.*

**Task 2**

> Your pay now arrives on a different day. From now on you get paid every Wednesday. Make your future deposits fit your payday.

*Success: a schedule change to Wednesday is confirmed.*

**Task 3**

Before reading it: take the laptop, open **⋯ → Start screen**, choose the same customer and **Pull failed yesterday**, press **Start**, and hand it back.

> Last week's deposit failed and your bank charged you a fee. Find out what happened, and try to get the fee back.

*Success: they can tell you that Vaulta can't refund the fee, and their request went to support. After they finish, ask: "So, are you getting the fee back?"*

**Task 4**

> Last one. Ask the assistant one thing you'd really want to know about your deposit. When it answers, rate the answer.

*Success: they get an answer or are passed to a person, and tap useful / wrong / confusing.*

## 4. While they work

Only say these:

| If they... | You say |
| --- | --- |
| Go quiet | "What are you thinking?" |
| Ask "what do I do?" | "What would you do if I weren't here?" |
| Ask "is this right?" | "What do you think?" |
| Ask "can I press this?" | "Do whatever you'd normally do." |
| Say they're done | "OK. What just happened, in your words?" |
| Are stuck for over 2 minutes | "Let's move on to the next one." (mark it N) |

## 5. Debrief (2 minutes)

> 1. How was that, in one sentence?
> 2. What was the easiest part? What was the most annoying?
> 3. Was there a moment you weren't sure whether your money would be taken?
> 4. Were the assistant's answers useful, wrong or confusing? Why?
> 5. If you needed a real person, would you know how to reach one?
> 6. From 1 to 7, how much would you trust this with your own money? Why that number?
> 7. If you could change one thing first, what would it be?
>
> That's it. Thank you!

## 6. Note-taker sheet (one per tester)

Tester: ______ Character: ______ Date: ______

| Task | Done? (Y / with help / N) | Time | Where they got stuck | Exact words they said |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |

AI ratings: useful __ wrong __ confusing __
Trust (1–7): __
First thing they would change: ______

**Mark "assistant misunderstood" separately from "user got stuck".** This version answers from fixed rules, so a wrong reply is not evidence about Claude or about your design.

## After each tester

1. Open **⋯ → Events** and copy the CSV into your results sheet, with the tester's number.
2. Save the recording.
3. Go back to the start screen and press **Reset** before the next person.
