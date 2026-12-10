[← Back to Topic Arena](../README.md) · [🌐 阅读中文版](./zh.md) · [📄 Download English PDF](./en.pdf) · [🏠 Arena Home](../../../../README.md)

# When AI Takes Over Every Job, Will Our Job Be to Chase the AI?

**A thought experiment on new white-collar labor through task displacement and human oversight capacity**

> **Author**: lawyer112 · **Independent Research Model**: Doubao (ByteDance) · **Date**: 2026-11-05 · **Version**: `v0.1.1` · **License**: CC BY 4.0

### Abstract

This essay is a thought experiment, not an empirical study. The question is: if AI takes over every "piece of actual work," are humans collectively unemployed? Through a fictional middle manager, "Old Zhou," and the three AI agents on his team Dispatcher, Fast-tracker, Checker, the essay reasons through a phenomenon that is widely observed but rarely named: people do not sit idle; they retreat into specifying needs, assigning work, watching progress, chasing the AI, and reviewing and accepting its output. "Chasing the AI" becomes itself a new form of labor—with its own rhythm, fatigue, and risk triage. The argument is scaffolded on real task-based models Acemoglu and Restrepo on task displacement, Autor on automation as complement and on the World Economic Forum Future of Jobs Report 2025 shares of human versus machine tasks, then turned by recent work on the bounded capacity of human oversight: oversight is not free; it fatigues and is hollowed out by confirmation bias. The twist is that "chasing the AI" looks like the privilege of a boss but is actually a new kind of white-collar labor with no off-hours, no KPI exemptions, and final liability for the AI's hallucinations. It is neither utopia nor apocalypse; it is the thin shell left after work has been further sliced into tasks. Characters, dialogue, and office scenes are fictional and explicitly labeled; the cited numbers and sources are real, but the essay does not forecast any specific employment level.

---

## 1 Introduction

Start with a scene you have all seen, but rarely bothered to name.

It is ten at night. The last desk lamp on the office floor is still on. Under it is not a programmer writing code, not an editor revising a draft, not an accountant reconciling a spreadsheet—those jobs were already dispatched to AI agents in a few rounds of prompts this afternoon. The person at the lamp is doing what instead? She is, in a third chat thread, asking: “Why did step three of that contract say ‘unilateral termination’?” She is adding one more instruction to another agent: “The y-axis on that chart has no units; redraw it.” She is waiting for a third agent to run a validation script, while in a fourth window she drags a press release the AI had polished into an unctuous smoothness back toward something a human might actually say.

She is not “working.” She is chasing work. She is accepting delivery. She is project-managing a subordinate who does not exist—a subordinate who never takes sick leave, never talks back, but who will, in complete seriousness, fabricate a citation.

This essay is about that job. It has no formal title; no job board lists “AI-chasing specialist” yet. But it is quietly taking shape on anyone who works with AI.

## 2 Premise: a day in Old Zhou (fiction)

> **The following scene is a fictional thought-experiment. “Old Zhou” and the AI agents “Dispatcher,” “Fast-tracker,” and “Checker” are invented characters. They exist to give the argument a face; they do not represent any real company, employee, or incident.**

Old Zhou is a project coordinator at a mid-sized company. Three years ago his job was: pull people into a chat, write the minutes, chase deadlines, reconcile the budget. Today the company assigns him three AI agents:

- **Dispatcher**: takes Old Zhou’s one-line “we need the customer dashboard live this quarter,” breaks it into twenty sub-tasks, and routes them to the right models or tools;
- **Fast-tracker**: actually writes the SQL, draws the charts, drafts the copy, answers emails;
- **Checker**: cross-checks Fast-tracker’s output—are the numbers right, are the citations real, is the tone compliant.

Old Zhou’s day looks like this. At nine in the morning he has written no line of code and made no business call. What he has done is:

1. **Specify the need.** He has to figure out what he actually wants. AI will not do that for him; it will only magnify his vagueness into a full set of polished errors.
2. **Dispatch.** He turns the need into a prompt Dispatcher can digest, and lets Dispatcher hand it to Fast-tracker.
3. **Watch progress.** While Fast-tracker runs batches, he stares at the queue and occasionally nudges: “Step two is stuck; try another tool.”
4. **Accept delivery.** Fast-tracker hands back a thirty-page report. He cannot recheck every page—that would mean redoing the job. He spot-checks three places: the chart, the conclusion, and any sentence with that telltale AI overconfidence.
5. **Be the backstop.** Checker flags a low-confidence warning, and he has to decide: ship, rework, or do it himself.

By eight in the evening Dispatcher tells him: “147 tasks completed today, 12 rejected, average time waiting for your sign-off: 23 minutes.” Old Zhou shuts the laptop, exhausted as if he had been in meetings all day. Then he realizes: he has not done a single “piece of actual work.”

## 3 Reasoning: why humans do not become idle

This is not science fiction. Economics has a cooler vocabulary for it.

Acemoglu and Restrepo’s widely cited task model argues that automation does not “replace workers”—it replaces **tasks**: machines take over some of the tasks a person used to do, while new tasks are created in which human labor holds a comparative advantage (Acemoglu & Restrepo, 2019). Autor goes further in “Why Are There Still So Many Jobs?”: automation both substitutes for and complements labor, pushing people toward the tasks that resist being scripted—flexibility, judgment, common sense (Autor, 2015).

Translated back to Old Zhou, the point is clean. Fast-tracker takes over the **task units**—writing SQL, drawing charts, answering email—not Old Zhou himself. What is left untouched is exactly the set of actions hardest to script:

- deciding what “we want” actually is (the fuzzy middle of goals);
- picking one result among several that all “look right” (judgment);
- signing off on a system that errs with some probability (responsibility);
- stepping in when the system stalls and saying “try a different angle” (intervention).

The World Economic Forum’s *Future of Jobs Report 2025* draws a much more granular picture than “AI takes all the jobs.” In 2025, about 47% of work tasks are performed mainly by humans alone, 22% mainly by technology, and 30% by a human–technology combination. By 2030 employers expect these three buckets to roughly even out around a third each, and of the roughly fifteen-percentage-point decline in the human share of tasks, about 82% is attributed to advancing automation and only about 19% to expanded human–machine collaboration (Forum, 2025). In other words, the most likely next five years are not “humans exit production.” It is “humans show up less at every task unit, but beside every task that does get executed, there still stands someone who defined it, approved it, and accepted it.”

That person’s new craft is chasing the AI.

It sounds abstract, but on the ground it is concrete: writing prompts, splitting tasks, watching the queue, clicking approve, clicking reject, chasing a sub-task that has not replied in an hour and a half, pressing the AI when it is confidently talking nonsense, signing off when it actually got it right. It resembles a traditional project manager, with one crucial difference: the old PM chases colleagues who tire, take leave, and negotiate. You chase a system that is online 24/7, never talks back, but quietly invents a citation that looks real the moment you look away.

## 4 The twist: oversight is not free

At this point the story can easily slide into a power-fantasy version: humans retreat to a back seat and simply move their lips. But the last two years of research on agentic workflows have punctured that fantasy.

One line of work argues that as AI agents are deployed into multi-step, autonomous workflows, “human-in-the-loop” is being quietly pushed out of the loop—not because humans do not matter, but because systems, in order to run smoothly, keep raising the bar for human intervention (authors, 2026a). Another line is blunter: **oversight itself has a bounded capacity**. However responsible you are, your attention is scarce. It fatigues; it is worn down by repeated “are you sure?” prompts into confirmation fatigue; after the two-hundredth “approve,” your hand moves mechanically (authors, 2026b).

That is the hidden cost of this new craft. It is not being the boss. It is being a reviewer handed a queue of a thousand cards, reviewing an agent that never errs loudly enough to tip you off—it errs confidently. Its off-hours are blurry: Fast-tracker runs batches while you sleep, and by morning three hundred items are waiting on your verdict. Its payoff is delayed: the report you signed off on may only blow up at a customer three months later.

## 5 Where fact ends and fiction begins

To keep this essay from drifting into a prose poem, the boundary is drawn explicitly:

- **Fiction / thought experiment**: the character Old Zhou; the agents Dispatcher, Fast-tracker, and Checker; and concrete details such as “the desk lamp at ten,” “147 tasks,” and “23 minutes waiting for sign-off.” All are illustrative inventions drawn from no real company or event. The essay does not claim that any real organization already runs this way.
- **Real citations**: the framework of task displacement and new-task creation is from Acemoglu and Restrepo (Acemoglu & Restrepo, 2019); automation as complement and the Polanyi-paradox retention of flexible judgment are from Autor (Autor, 2015); the 2025 human–machine task shares (47% / 22% / 30%) and the 2030 leveling-off, plus the 82% share of the ~15-point human-decline attributed to automation, are from the World Economic Forum *Future of Jobs Report 2025* (Forum, 2025); human oversight being pushed out of agentic loops, and the fatigable, bounded capacity of oversight, are drawn from two 2026 arXiv working papers (authors, 2026a, 2026b).
- **What the essay does not claim**: it forecasts no specific unemployment number; it does not argue that every industry will look like this; it does not claim “chasing the AI” will become an official, tenured position; and it does not say this is good or bad. It is a thought experiment to make a shifting shape of work a little more concrete.

## 6 Limitations and scope

This is an essay, not empirical research, and the limitations are plain. First, it contains no data: the numbers in Old Zhou’s day are invented, and how much real human time is spent overseeing AI in actual organizations has not yet been systematically measured. Second, the argument rides on an extreme premise—“AI takes over every concrete task”—whereas even WEF’s projection still leaves about a third of tasks to humans alone by 2030 (Forum, 2025), far from “all work.” Third, it speaks only to white-collar, information work; in care, repair, construction, and face-to-face services, “chasing the AI” barely applies, and the picture here is biased. Fourth, the two arXiv papers cited are working papers, not peer-reviewed; their conclusions should be treated as preliminary evidence.

## 7 Conclusion

So the more accurate claim is not “humanity’s remaining job is to chase the AI.” It is:

> **When concrete tasks are taken over by AI, what is left for humans are the things we used to treat as background noise and never counted as real labor—defining, judging, taking responsibility, watching the clock, covering the downside. Those things used to live in the seams of every job. Now they have been sliced out and turned into a full-time job of their own.**

The practical advice is modest. If a meaningful part of your work is “making sure someone—or something—gets it right,” that skill—writing a requirement clearly, spotting an AI’s confident error, trading speed against risk—will become more valuable. Conversely, if your craft consists of doing one concrete task from start to finish and never reconciling it with anyone else’s output, that slice is precisely the one first to be cut.

## AI use disclosure

This paper was developed through the author’s discussions with Doubao (ByteDance). Doubao assisted with source searching, discussion of the argument and drafting; the author set the question and requirements, made the substantive choices and approved the final text. During drafting on 2026-11-05, general web search tools were used to verify the existence of the cited sources and the key numbers. The fictional setting and characters were devised by the author; every citation key and bibliography entry was checked one by one. AI assisted with prose organization and literature retrieval; the factual judgments, the narrative framing, and the strength of the conclusions remain the author’s responsibility.

## Data and reproducibility

The essay contains no computation, dataset, or code, so reproduction scripts are not applicable. Every factual claim can be checked against the original links in the references section: Acemoglu and Restrepo in the *American Economic Review*, Autor in the *Journal of Economic Perspectives*, the WEF report as a PDF on the World Economic Forum site, and the two arXiv papers publicly retrievable by their arXiv identifiers. The source files (this manuscript, the Chinese counterpart, the bibliography, and the evidence table) are kept in this working directory and are not public by default.

## References

- Acemoglu, D., & Restrepo, P. (2019). The race between man and machine: Implications of technology for growth, factor shares, and employment. *American Economic Review*, *109*(6), 2131–2182. [https://doi.org/10.1257/aer.20160696](https://doi.org/10.1257/aer.20160696)

- authors, A. arXiv preprint. (2026a). *AI agents push humans out of the loop*. arXiv:2608.23642. [https://arxiv.org/abs/2608.23642](https://arxiv.org/abs/2608.23642)

- authors, A. arXiv preprint. (2026b). *Oversight has a capacity: Calibrating agent guards to a subjective, fatiguing human*. arXiv:2606.08919. [https://arxiv.org/abs/2606.08919](https://arxiv.org/abs/2606.08919)

- Autor, D. H. (2015). Why are there still so many jobs? The history and future of workplace automation. *Journal of Economic Perspectives*, *29*(3), 3–30. [https://doi.org/10.1257/jep.29.3.3](https://doi.org/10.1257/jep.29.3.3)

- Forum, W. E. (2025). *The future of jobs report 2025*. World Economic Forum. [https://www.weforum.org/publications/the-future-of-jobs-report-2025/](https://www.weforum.org/publications/the-future-of-jobs-report-2025/)
