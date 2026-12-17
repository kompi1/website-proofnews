---
title: "Can AI Detectors Tell If You Used ChatGPT? The Score Is Not Proof"
description: "Can AI detectors tell if you used ChatGPT? Sometimes they spot unedited machine text, but independent studies show they also miss edited AI writing and falsely flag honest human work — so a score alone is not proof."
pubDate: 2026-12-12
category: 'Technology'
verdict: 'Misleading'
---

<picture>
<source srcset="/img/1518770660439-4636190af475-1000.avif" type="image/avif">
<source srcset="/img/1518770660439-4636190af475-700.webp" type="image/webp">
<img src="/img/1518770660439-4636190af475-700.webp" alt="Close-up of a computer circuit board with chips and traces" width="1000" height="563" fetchpriority="high" decoding="async">
</picture>

*A circuit board does not remember who typed a sentence. An AI detector sees only the finished text, and from that text it must guess.*

A student hands in an essay she wrote herself and is told a website has scored it as 87 percent artificial intelligence. A job applicant is rejected after a cover letter is flagged. A teacher pastes a suspicious paragraph into a free checker, gets a red warning, and treats the number as a confession. Versions of this scene have played out in classrooms, newsrooms and hiring offices ever since ChatGPT made fluent machine writing available to anyone with a browser. Behind each of them sits the same confident claim: that software can look at a piece of writing and tell whether a person or a chatbot produced it.

Can AI detectors tell if you used ChatGPT? The honest answer is narrower and less satisfying than the sales pages suggest. The best modern tools can often recognise long, unedited, default-style machine text, and a 2025 independent working paper found some commercial detectors making very few mistakes on clean test passages. But the wider research record shows detectors missing AI text that has been edited or paraphrased, disagreeing with one another, and — most seriously — falsely accusing human writers, especially people writing English as an additional language. A detector score is a statistical guess about style. It is not a fingerprint, not a recording, and not proof.

That distinction matters because the consequences are not statistical. A false flag can mean a failed assignment, a disciplinary hearing, a lost job opportunity or a public accusation of cheating. A missed detection can mean the opposite injustice: work that was outsourced to a model sails through while honest writers are interrogated. Any tool used to judge people has to be judged itself, and when researchers have done that carefully, the results have repeatedly fallen short of the certainty implied by a single percentage on a screen.

## What an AI detector actually measures

The first misunderstanding is about what these tools do. A plagiarism checker compares a document against a database of existing texts and looks for matching passages. An AI detector has no such database of everything ChatGPT has ever produced, because chatbot output is generated on demand and is usually not stored in a public archive that a checker can search. Instead, a detector examines the text in front of it and estimates how closely its patterns resemble machine writing.

Researchers and vendors describe a few recurring signals. One is predictability, sometimes discussed through a measure called perplexity: language models tend to choose words that are statistically likely to follow the words before them, so very predictable prose can look machine-like. Another is uniformity of rhythm, sometimes called burstiness: human writing often mixes short, punchy sentences with longer, winding ones, while default chatbot output can be smoother and more even. Modern commercial detectors are generally trained classifiers, meaning they have been shown large collections of human and machine text and have learned whatever statistical patterns separate the two in their training data.

Notice what is missing from that description: authorship. The detector does not know who sat at the keyboard, what drafts existed, what notes were used, or whether a human edited a machine draft for an hour. It knows only that certain word choices and sentence shapes were more common in one training pile than the other. That is why formal, careful, formulaic human writing — legal prose, technical documentation, encyclopedia entries, exam answers written to a template — can trip the same wires as a chatbot. Predictability is not a confession. Plenty of people write predictably on purpose, because clarity, convention or a second language rewards safe constructions over flamboyant ones.

It is also why the target keeps moving. ChatGPT is not one fixed voice. Models are updated, settings differ, prompts differ, and a user can ask for slang, errors, short sentences or a particular author's manner. A detector trained on yesterday's default output may be looking for a style that today's model, or today's prompt, no longer produces. The contest is not like testing a liquid for a chemical that stays put. It is more like trying to identify a forger whose handwriting changes every few months and who will happily imitate yours if asked.

ProofNews has examined neighbouring versions of this problem before, from <a href="/blog/does-using-chatgpt-make-you-dumber-fact-check/">does using ChatGPT make you dumber</a> to <a href="/blog/ai-replace-programmers-claim-fact-check/">will AI replace programmers</a>. The pattern is familiar: a real capability gets inflated into a certainty the evidence cannot carry. Detection is the same story told from the other side. The question is not whether the tools ever work. It is whether they work well enough, consistently enough, and fairly enough to accuse a specific person. On that test, the record is sobering.

## The company that built ChatGPT could not reliably spot it

The most telling early data point came from OpenAI itself. On 31 January 2023, the company released a free AI text classifier and, to its credit, published its weaknesses alongside the launch. In OpenAI's own evaluation on a challenge set of English text, the classifier correctly identified only 26 percent of AI-written text as likely AI-written, while incorrectly labelling human-written text as AI-written 9 percent of the time. In other words, it missed roughly three quarters of the machine text and still accused about one in eleven human texts.

OpenAI warned that the tool was very unreliable on texts below 1,000 characters, performed worse outside English, and was unreliable on code. It also noted the obvious evasion route: AI text edited by a person can slip past a classifier. Less than six months later, on 20 July 2023, OpenAI withdrew the classifier, adding a note that it was no longer available due to its low rate of accuracy. The company that built the model had tried to build the detector, measured it honestly, and taken it down.

That history does not prove that every later detector is equally weak. Commercial tools have had more time, more data and strong commercial incentives to improve, and some independent evidence suggests real improvement, which we will come to. But OpenAI's retreat should permanently retire the idea that detection is a solved problem with a tidy percentage attached. If it were simple, the firm with the deepest knowledge of the generator would not have abandoned its own attempt within half a year.

## Independent tests found tools that were neither accurate nor reliable

The landmark independent evaluation of the first detector wave came from Debora Weber-Wulff and colleagues, published in the International Journal for Educational Integrity in 2023. The researchers tested 14 tools — 12 publicly available systems plus two commercial ones, Turnitin and PlagiarismCheck — on 54 English documents whose true origin was known. The set included human-written text, human text machine-translated into English, ChatGPT-generated text, ChatGPT text edited by humans, and ChatGPT text paraphrased by machine.

Their conclusion was blunt: the available detection tools were neither accurate nor reliable, and they were biased towards classifying output as human-written rather than detecting AI-generated text. No tool topped 80 percent accuracy in the reporting of the study. The breakdown by document type is where the claim collapses. Accuracy was high for recognising human-written text, at about 96 percent, and lower for pure machine-generated content, at about 74 percent. Once a human edited the machine text, accuracy fell to about 42 percent. Once the machine text was paraphrased by another machine, it fell to about 26 percent — a figure that should embarrass any tool marketed as a gatekeeper, because paraphrasing is neither exotic nor difficult.

Read those numbers as a student, teacher or employer would experience them. A lazy, unedited paste from a chatbot might be caught. A student who generates a draft and then rewrites it in their own words — exactly the behaviour every integrity policy worries about — becomes much harder to catch. Meanwhile the honest writer is not safe either: some tools produced false positives on human and machine-translated human text. The detector is thus weakest precisely where the stakes are highest. It is most confident about the easiest cases and least dependable about the contested ones, which is the opposite of what an accusation tool needs to be.

Later independent work pointed in the same direction. Reviews of the research summarise a 2024 preprint by Mike Perkins and colleagues that tested six detectors on 805 texts and found overall accuracy of 39.5 percent, falling to 17.4 percent on texts modified to evade detection. Preprints deserve more caution than peer-reviewed studies, and detector versions change, so no single figure should be treated as eternal. But the direction of travel across independent tests in 2023 and 2024 was consistent: editing, paraphrasing and deliberate evasion degraded performance sharply, and vendor headline numbers did not survive contact with harder, more realistic documents.

<picture>
<source srcset="/img/1554224155-6726b3ff858f-1000.avif" type="image/avif">
<source srcset="/img/1554224155-6726b3ff858f-700.webp" type="image/webp">
<img src="/img/1554224155-6726b3ff858f-700.webp" alt="Paperwork, receipts and a calculator spread across a desk" width="1000" height="563" loading="lazy" decoding="async">
</picture>

*Paperwork invites a comforting illusion: that every document carries a verifiable origin. A detector score is an estimate, and estimates need error rates attached.*

## The false-positive problem falls hardest on non-native English writers

If missed detections are the quiet failure, false positives are the cruel one. The most cited evidence comes from a Stanford study by Weixin Liang and colleagues, published in the journal Patterns in 2023 under a title that leaves little room for doubt: GPT detectors are biased against non-native English writers. The team ran seven widely used detectors over 91 essays written by non-native English speakers for the TOEFL exam and 88 essays by United States eighth-grade students. Every essay was human-written.

The detectors were near-perfect on the American school students' essays. On the TOEFL essays, they classified an average of 61.22 percent as AI-generated. All seven detectors unanimously flagged 18 of the 91 essays, and 89 of the 91 — about 97 percent — were flagged by at least one detector. Sit with that for a moment. If a teacher had chosen almost any of those tools and trusted it, nearly every honest non-native writer in the sample could have been accused by somebody's software.

The mechanism is not mysterious, and it is not a conspiracy. Senior author James Zou explained that detectors typically score text using perplexity, which correlates with the sophistication of the writing. Non-native speakers, writing carefully in an additional language, naturally use a narrower vocabulary, simpler syntax and safer grammatical constructions. Those are exactly the features that make text look predictable, and predictable is what the detector has learned to call machine-made. When the researchers enriched the vocabulary of the non-native essays, the false-positive rate dropped dramatically, which confirms the point: the tools were substantially detecting simpler English, not detecting a chatbot.

Stanford's summary of the work warned against putting faith in detectors described as unreliable and easily gamed, and Zou cautioned that the stakes for students are too high to trust these technologies without rigorous evaluation. That warning has aged well. It also exposes a fairness problem that no average accuracy figure can hide. A tool can boast a low overall false-positive rate while concentrating its errors on a specific group — international students, recent immigrants, professionals writing in a second language — who are often the least positioned to fight an accusation. An average is a place where unequal harm goes to hide.

Vendors have responded that newer systems perform better. Turnitin, for example, has published its own evaluation reporting no statistically significant bias against English language learners, with false-positive rates of about 0.014 for English learner samples and 0.013 for native English samples in documents meeting its 300-word requirement, based on nearly 2,000 English learner writing samples. That is relevant evidence and it may reflect genuine improvement in that particular product. It is also vendor-run testing on a changed model, which is a different kind of evidence from an independent peer-reviewed study. Both things can be true: tools may have improved since 2023, and the burden of proof for fairness still sits with the people selling the accusation.

## What the vendors' own numbers actually say

Even taken at face value, vendor claims are more qualified than the marketing built on top of them. Turnitin has said its document-level false-positive rate is under 1 percent, but that figure applies to documents scored as containing 20 percent or more AI writing, and the company has acknowledged a sentence-level false-positive rate of about 4 percent — roughly one in twenty-five highlighted sentences may be human after all. It has also suppressed low scores in the 1 to 19 percent range because they are unreliable. A tool that hides its own low-confidence zone is telling users something important about how much trust a number deserves.

Vanderbilt University did the arithmetic that every institution should do. Turnitin's AI detector was enabled for customers in April 2023; Vanderbilt tested it for several months and then, on 16 August 2023, disabled it for the foreseeable future. The university noted that it had submitted 75,000 papers to Turnitin in 2022. At the claimed 1 percent false-positive rate, around 750 student papers a year could have been incorrectly labelled as partly AI-written. Vanderbilt also objected that it had no insight into how the tool worked and that detectors were more likely to label non-native English speakers' text as AI-written. Its conclusion deserves quoting in spirit if not at length: it did not believe AI detection software was an effective tool that should be used.

That calculation generalises far beyond one university. Small error rates sound harmless until they meet large populations. A 1 percent false-positive rate in a school of a thousand students is ten wrongly flagged students. In a national exam system, a hiring platform or a publishing pipeline, it is a steady stream of innocent people asked to prove a negative — prove you did not use a chatbot — which is close to impossible from a finished document alone. Meanwhile the students who actually outsourced their work and edited the output are, per the independent tests, the ones most likely to pass. A system that punishes the honest and misses the careful cheat is not merely imperfect. It is pointed in the wrong direction.

There is a useful comparison with another technology that promises to read guilt from a signal. ProofNews has previously asked <a href="/blog/lie-detector-tests-detect-lies-fact-check/">whether lie detector tests detect lies</a>, and the answer rhymed: a measurable signal, an overconfident interpretation, and real people caught in the gap. AI detectors measure textual regularity. Treating regularity as dishonesty is an interpretive leap, and leaps are where false accusations live.

## Have newer detectors fixed the problem?

Fairness to the technology requires acknowledging the strongest recent evidence in its favour. In September 2025, Brian Jabarian and Alex Imas issued a working paper, circulated through the National Bureau of Economic Research, evaluating three leading commercial detectors — Pangram, OriginalityAI and GPTZero — plus an open-source model, on a large corpus spanning genres, lengths and generating models. The human passages numbered about 1,992 across six genres, including blog posts, reviews, news, novel excerpts and resumes, with matched AI counterparts from four large language models. At a standard threshold, the commercial tools' false-positive rates were at or below about 1 percent, with Pangram essentially at zero across most thresholds, while the open-source model performed far worse. False-negative rates for the best tools were also low on those passages.

That is a genuinely encouraging result, and it suggests the best commercial detectors of 2025 are not the flimsy tools of early 2023. But three caveats keep it from settling the question. First, it is a working paper, circulated for discussion and not peer-reviewed at issuance, so its findings carry less weight than a journal article that has survived refereeing. Second, it tested no student essays — the very setting where accusations bite hardest and where the Stanford bias was found — and its human texts were clean published-style passages rather than timed exam writing by multilingual students. Third, performance varied by tool and by condition: after a paraphrasing or humanising rewrite, some detectors' miss rates climbed steeply, with GPTZero missing a large share of rewritten text in the reported tables while Pangram held up far better. In other words, even the good-news study says the answer depends on which detector, which threshold, which genre and how much editing happened.

That dependence is the real finding of the whole literature. There is no single thing called AI detection accuracy. There is a matrix of tools, versions, thresholds, text lengths, languages, genres and evasion methods, and a number quoted without its coordinates is marketing, not measurement. A vendor can choose the threshold that flatters false positives and quietly accept more misses, or choose the threshold that catches more AI text and quietly accuse more humans. Every accuracy claim is a trade-off wearing a costume. The honest question to ask any detector is not what is your accuracy, but accurate at what, on whose writing, at what threshold, tested by whom, and what happens to the people in the error column.

## A claim-versus-evidence check

| What the claim implies | What the evidence shows |
| --- | --- |
| A high score proves ChatGPT wrote the text | OpenAI's own classifier caught 26% of AI text and falsely flagged 9% of human text before being withdrawn in July 2023 |
| Detectors catch students who cheat | In Weber-Wulff et al. (2023), accuracy fell to about 42% on human-edited AI text and about 26% on machine-paraphrased AI text |
| False accusations are rare for everyone | Seven detectors flagged an average of 61.22% of human TOEFL essays by non-native English writers (Liang et al., 2023) |
| A 1% error rate is negligible | Vanderbilt calculated that 1% of its 75,000 yearly papers meant about 750 wrongly flagged students, and disabled the tool |
| Modern tools have solved it | A 2025 NBER working paper found some commercial tools near 0–1% false positives on clean passages, but it was not peer-reviewed and tested no student essays |

<picture>
<source srcset="/img/1447433589675-4aaa569f3e05-1000.avif" type="image/avif">
<source srcset="/img/1447433589675-4aaa569f3e05-700.webp" type="image/webp">
<img src="/img/1447433589675-4aaa569f3e05-700.webp" alt="A bright nebula and stars in deep space" width="1000" height="563" loading="lazy" decoding="async">
</picture>

*Looking for a single tell in machine writing is like looking for one star that explains the sky. The patterns are real, but they shift.*

## What should happen instead of trusting the score

None of this means teachers, editors and employers must shrug at machine-written submissions. It means the evidence for an accusation has to come from somewhere stronger than a style score. Process evidence beats product guessing: drafts, notes, version history, sources a writer can discuss, and the ability to explain choices in the work. Assessment design beats surveillance: assignments tied to class discussion, local data, personal observation or staged milestones are harder to outsource wholesale and easier to verify. Conversation beats confrontation: a student who can talk through an argument probably wrote it, whatever a website says, and a student who cannot has revealed something no percentage could.

Where detectors are used at all, the research supports treating them as a weak signal that prompts a closer human look — never as the verdict, never as the sole basis for a penalty, and never without telling the accused person what tool was used, what score it gave and what its known error rates are for writers like them. Institutions should demand independent validation on their own populations, including multilingual writers, before deployment, and should publish how many flags were overturned on appeal. A tool whose errors cannot be appealed is not an integrity system. It is an oracle, and oracles have a poor record in education.

Writers who are falsely flagged are not powerless, either. Keeping drafts and version history, saving research notes, and being able to describe how a piece was built are the practical defences, precisely because they supply the process evidence a detector lacks. Citing the published research — particularly the Stanford findings on non-native writers — is legitimate in an appeal, as is asking what threshold was used and whether the document even met the tool's own length and confidence requirements. The burden should never have shifted to the accused, but until institutions catch up with the evidence, a paper trail is a writer's best friend.

It is also worth saying what would change this verdict. A detector validated independently, in peer-reviewed work, on realistic student and workplace writing, across native and non-native writers, with published false-positive and false-negative rates at stated thresholds, robust to ordinary editing and paraphrasing, would deserve a different hearing. The 2025 working paper hints that the best commercial tools may be moving towards that standard on clean text. Hints are not proof, and the history of this field — grand claims, quiet withdrawals, universities switching the feature off — is exactly why proof, rather than promise, has to be the standard.

## The Verdict

Misleading. Can AI detectors tell if you used ChatGPT? Sometimes, under favourable conditions: long, unedited, default-style machine text, scored by a strong modern commercial tool, will often be recognised, and the best recent independent testing found very low error rates on clean passages. But as a general claim — that a detector score tells you who wrote a document — it misleads. OpenAI withdrew its own classifier after it caught only 26 percent of AI text while falsely flagging 9 percent of human text. Independent testing of 14 tools found none accurate or reliable, with accuracy collapsing to about 26 percent on paraphrased AI text. Seven detectors falsely flagged an average of 61.22 percent of honest essays by non-native English writers. And Vanderbilt University, facing roughly 750 potentially wrongful flags a year at the vendor's own claimed error rate, switched the tool off.

A detector measures how predictable a text is. Predictability is a property of style, schooling, language background and genre — not a record of authorship. Until a tool can prove otherwise on the people it will actually be used against, its score belongs in the same category as a raised eyebrow: a reason to ask questions, never a reason to convict. The students, applicants and writers on the receiving end deserve evidence. A percentage is not evidence. It is a guess with good graphic design.

## Sources

- [Stanford HAI: AI-detectors biased against non-native English writers](https://hai.stanford.edu/news/ai-detectors-biased-against-non-native-english-writers)
- [Vanderbilt University: Guidance on AI detection and why we're disabling Turnitin's AI detector](https://www.vanderbilt.edu/brightspace/2023/08/16/guidance-on-ai-detection-and-why-were-disabling-turnitins-ai-detector/)
- [Weber-Wulff et al.: Testing of detection tools for AI-generated text, International Journal for Educational Integrity](https://link.springer.com/content/pdf/10.1007/s40979-023-00146-z.pdf?error=cookies_not_supported&code=3385dbf1-11c7-4d50-aed6-327ed0c6bce9)
- [Jabarian and Imas: Artificial Writing and Automated Detection, NBER Working Paper 34223](https://econpapers.repec.org/paper/nbrnberwo/34223.htm?ref=nep-mac)
