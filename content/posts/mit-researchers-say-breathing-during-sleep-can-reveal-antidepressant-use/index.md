---
title: "MIT researchers say breathing during sleep can reveal antidepressant use"
description: "MIT researchers trained an AI model on sleep breathing and EEG data to detect antidepressant use from a bedroom sensor, suggesting a way to spot when patients stop taking medication."
date: 2026-12-10
draft: false
categories: ["Research"]
tags: ["MIT", "AI", "healthcare", "Models"]
image_alt: "A bedside sensor monitors sleeping breathing as an AI model detects medication use."
image_caption: "Breathing data from sleep points to antidepressant use"
why_today: "The report ties a low-friction home sensor to medication adherence, a practical use case with immediate clinical relevance rather than a lab-only demo."
source_urls: ["https://news.mit.edu/2026/ai-sensor-can-tell-when-someone-takes-an-antidepressant-1209"]
origin_urls: ["https://news.mit.edu/2026/ai-sensor-can-tell-when-someone-takes-an-antidepressant-1209"]
---

Researchers at MIT’s Computer Science and Artificial Intelligence Laboratory say they have built an AI model that can detect signs of antidepressant use from breathing during sleep, using a contactless sensor placed in the bedroom. In an open-access paper published Dec. 1 in Nature Biomedical Engineering, the team said the system could help clinicians notice changes in treatment without asking patients to log anything or use an app.

The work is aimed at a problem the researchers say is common in depression care: about half of people with major depression are no longer taking their medication as prescribed within six months of starting. The source says some stop because of side effects, while others feel better and question whether they still need treatment. Missing doses can increase relapse risk, and clinicians often learn about it only if patients remember to report it.

To build the model, the team used breathing and EEG recordings collected at the same time. It learned to predict patterns of brain activity from breathing alone, then used that intermediate step to detect antidepressant use. After training, the system needed only the breathing signal captured by radio waves tracking the rise and fall of a person’s chest.

The researchers tested the model on 62,606 nights of sleep from 20,552 people across six datasets, including about 1,800 people taking antidepressants. In the team’s in-home data, where some participants were monitored nightly for a year or more, it tracked changes over time. Shown two nights of sleep, one with antidepressant use and one without, it identified them correctly about 84% of the time; on a separate dataset it had not seen during training, accuracy rose to 87%.

Lead author Ali Mirzazadeh said the model showed clear trends night by night: starting an antidepressant raised scores, stopping produced a gradual taper, and inconsistent use caused scores to rise and fall. For one participant with detailed dosing records, about four consecutive nights of data were enough to reliably detect a change in dose. The researchers say a psychiatrist could use the system for an early signal that a patient has stopped medication, while clinical trials could use it as an objective check on adherence.

The team also described a longer-term possibility: a version that might help gauge how strongly a medication is affecting someone, which could shorten the trial-and-error period of finding the right antidepressant. The researchers said that would need further study, and that the work so far was retrospective and relied on existing sleep data, with medication use in those datasets largely self-reported.

## Sources

- [An AI sensor can tell from thin air when someone is taking an antidepressant](<https://news.mit.edu/2026/ai-sensor-can-tell-when-someone-takes-an-antidepressant-1209>)
