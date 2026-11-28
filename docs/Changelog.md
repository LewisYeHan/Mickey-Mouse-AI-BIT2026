# Changelog

The full history is in the Git log. This file lists the main changes between versions. Each version is also marked with a Git tag, so two versions can be compared with `git diff v2.0-stage2 v3.0-final`.

## V3.0 Final (Stage 3, 28 Nov 2026), tag `v3.0-final`

**Teacher feedback on Markdown V2.0**

* Part 1 reordered: System Software is now 1.1 and Operating Systems is 1.2 ("system software should go before operating system"). Files renamed (their history is kept); titles, figures, glossary, quiz tags and every link updated. Kernel designs moved into 1.2 so they are taught once.
* More figures for the other resources to build on: process states (Figure 1.3), a Task Manager screenshot (1.4), the FCFS / Round Robin / SJF comparison (1.5), a folder tree (1.8), a redrawn concept map (1.10), and the forward and backward chaining figures in 2.2 (2.4, 2.5) in place of Mermaid code.

**General Stage 2 feedback (navigation, answers and activities)**

* Clickable contents: the "In this section" line at the top of 1.1, 1.2, 1.3, 1.5, 2.1, 2.2 and the Module Outline now links to every heading, as 2.3 to 2.7 already did.
* Answers no longer sit directly after the exercises: the practice answers in all eight teaching sections are now in fold-out boxes, like the quiz answer keys and lab feedback. The PDF copy prints them open.
* Real photos where the text names real hardware: a CPU (1.1 Section 2), a BIOS chip and CMOS battery (1.1 Section 4), a RAM module (1.2 Section 9), an SSD (1.3 Section 2) and IBM's Deep Blue (2.5 Section 6, with a short paragraph on how it used minimax and alpha-beta pruning). All are from Wikimedia Commons and credited in the caption and in `docs/Figure_Sources.md`.
* Four new hands-on labs that use real tools, each with steps, screenshots of what learners should see, an observation task, reflection questions, feedback and a no-computer fallback: *Find Your Computer's System Software* (1.1, Windows System Information and Device Manager), *Follow an App from File to Process* (1.3, Task Manager), *Chat with ELIZA* (2.1, an online copy of the 1966 chatbot) and *Run a Forward-Chaining Engine in Python* (2.2).

**Teacher feedback on PPT V1.0 and Stage 1 feedback**

* The two figures with Disney character silhouettes and ALL-CAPS text were replaced with redrawn diagrams that match the text (Figures 1.1 and 1.2). The boot figure's steps now match the six numbered steps.
* `docs/Figure_Sources.md` added: every figure with who made it, how, and its source.

**Mini lecture SW3**

* 1.2 Section 8 now has the mini lecture's content: the Task Manager hook, the chess simul analogy, concurrency vs. parallelism, waiting and finish times, a worked example with jobs A = 3, B = 2 and C = 1 under three methods, starvation, context-switch cost and the time-slice trade-off.
* The *Be the Scheduler* game is in `activities/be_the_scheduler/` and opens offline, with a paper version and answers in 1.2.

**Own review and consistency checks**

* New 1.2 Section 10, Files and File Systems, with practice questions and glossary terms.
* 2.2: a logic-symbol table before the symbols are used; `∀x` added; the forward-chaining stop rule corrected ("until no rule adds a new fact"); conflict resolution now says rules *match* and one *fires*, with a genuinely more specific Rule 2; a worked resolution-by-contradiction example and a numeric Bayes example.
* 2.1: Strengths and Limitations table (replacing a link to a deleted file) and the Physical Symbol System Hypothesis. 2.5: STRIPS named. 2.7: the scholarship story now describes 2.1 correctly (Merit Scholarship for Sammy, Excellence Scholarship for Alex).
* Learning goals and "Before you start" added to 1.1, 1.2, 1.3, 2.1 and 2.2, so every teaching section (1.1–1.3, 2.1–2.5) now has them.
* 2.7: the closing note moved here from the Module Outline, as "A Note from Team Mickey Mouse".
* Part 1 quiz: two scheduling questions added (15 questions).
* Module Outline rewritten with intended learners, prerequisites, learning outcomes, a reading order and correct section descriptions.
* README rewritten for the final version; student ID numbers removed.
* Project plan moved from `content/` to `docs/project/` and corrected; unused and duplicate images removed; draft status markers removed.
* Team cross-check of the glossaries (27 Nov): 13 missing terms added to 1.4 (for example user mode, process states and the three kernel designs) and 12 to 2.6 (for example match and fire, truth table and goal test).
* Team cross-check of all sections (27 Nov): fixes from the members' reviews. 1.1 drivers note, firmware and NVRAM wording; 1.2 priority scheduling, heap, Round Robin wording, threads in a tab; 1.3 lab screenshot captions in the right order, Electron speed, Flutter and React Native, installable web apps, threads and processes in browsers; 2.1 Figure 2.1 alt text, rules as data, AI winter, GOFAI, ELIZA reflection, strengths table; 2.3 instance-of in the lab, majors-in rule, graph speed claim; 2.4 Reflection 3 answer, R6 restart, Professor Pixel, XCON maintenance; 2.5 DFS stack order, Key Takeaways, UCS condition; matching wording in the 1.4 and 2.6 glossaries and the 1.5 and 2.7 quizzes.
* Quality check by Goh Ye Han (28 Nov): 2.2 now teaches affirming the consequent (§3) and gives the certainty-factor range (§9), and its wording was made plainer; 2.4 lab notes the restart-at-R1 strategy; Mei's frame in the 2.3 lab gets its Name slot; XCON/DENDRAL sentence moved in 2.4; 1.5 and 2.7 renamed "Part 1/Part 2 Summary and Quiz"; the Module Outline says Byte first appears in Figure 2.1; the 1.1 summary says 32-bit / 64-bit for UEFI and the lab dates are read as day/month/year; the 2.7 Q19 lab name corrected; missing headings added to the contents lines of 2.3, 2.4, 2.5 and 2.7; 10 terms added to 1.4 and 7 to 2.6; American spelling used throughout; *Be the Scheduler* no longer loads online fonts, so it opens fully offline.
* Final additions (28 Nov), from cross-check suggestions first left out: labs numbered by section (Lab 1.1 to Lab 2.5) with every link and quiz reference updated; Linux steps in Labs 1.1 and 1.3; two new practice questions with answers in 1.1, 1.3, 2.1 and 2.4; the source of the Figure 2.3 photo found and credited (Computer History Museum, courtesy of Stanford University) and the photo file made smaller (from Goh Ye Han's check); the project plan's last task ticked when the final version was tagged.
* Last cross-check suggestions (28 Nov, evening): Part 1 quiz now 19 questions (new questions on system calls, kernel designs, page faults and FCFS; the concurrency statement reworded and moved to Part C); Part 2 quiz now 23 questions (new Part E on minimax and hill climbing); communication, games and database rows added to the 1.3 types table; a table in 2.3 §5.2 shows how a knowledge graph differs from a semantic network.

## V2.0 (Stage 2, 7 Nov 2026), tag `v2.0-stage2`, commit `0070044`

* Part 2 (Symbolic AI) written: 2.1 to 2.5, glossary, summary and 21-question quiz, with labs in 2.3 to 2.5.
* Part 1 moved into `content/Part_1/` and expanded; glossary and summary added.
* 2.5 Strengths and Limits and 2.7 NLP were planned but dropped on 5 Nov to keep the scope to lecture chapter 4.

## V1.0 (Stage 1 resubmission, 27 Oct 2026), tag `v1.0-stage1`, commit `95f1d18`

* Part 1 (Software) written: Operating Systems, System Software, Application Software, summary.
* ASCII diagrams replaced with images after Stage 1 feedback.
