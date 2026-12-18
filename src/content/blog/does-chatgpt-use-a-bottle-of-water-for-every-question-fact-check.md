---
title: "Does ChatGPT Use a Bottle of Water for Every Question? No — the Bottle Covered 10 to 50 Answers"
description: "Does ChatGPT use a bottle of water for every question? No: the original research put one 500-millilitre bottle at roughly 10 to 50 medium-length answers, and newer company measurements put a typical prompt at a fraction of a millilitre to about 12 millilitres depending on what is counted."
pubDate: 2026-12-18
category: 'Technology'
verdict: 'False'
---

<picture>
<source srcset="/img/1520942702018-0862200e6873-1000.avif" type="image/avif">
<source srcset="/img/1520942702018-0862200e6873-700.webp" type="image/webp">
<img src="/img/1520942702018-0862200e6873-700.webp" alt="Digital technology imagery representing an AI chatbot answering questions online" width="1000" height="563" fetchpriority="high" decoding="async">
</picture>
*Every chatbot answer is computed somewhere physical, in a data centre that uses electricity and, often, water for cooling. Photo: self-hosted archive image.*

It is one of the most repeated statistics in the debate over artificial intelligence: every question you ask ChatGPT supposedly uses up a bottle of water. The claim appears in social-media posts, classroom slides, opinion columns and comment threads, usually as a warning that a casual chat with a bot quietly drains half a litre from some reservoir. It is vivid, it is easy to picture, and it is wrong in the form in which it usually travels.

The bottle is real, but it never belonged to a single question. It comes from research published in 2023 which estimated that the GPT-3 model needed roughly one 500-millilitre bottle of water for somewhere between 10 and 50 medium-length responses, depending on where and when it was running. Somewhere between that paper and a million reposts, the words "10 to 50 responses" fell off, and a bottle shared by dozens of answers became a bottle emptied by every single one. A second, separate estimate — about 519 millilitres for one 100-word email written with GPT-4 — then gave the shortened version a fresh coat of paint.

That does not mean AI is water-free, and this fact-check is not a claim that data centres have no environmental cost. They do, and the totals are large. But a number that is off by one to three orders of magnitude helps nobody: it makes ordinary users feel guilty about the wrong thing, and it lets the genuinely important questions — where data centres are built, how they are cooled, what powers them, and how much water they use in total — hide behind a meme. This article traces where the bottle came from, what the companies that run these systems now say a prompt actually uses, why the published figures range from a few drops to a bottle, and what would have to be true for the viral version to hold.

## Where the Bottle Actually Came From

The trail starts in April 2023, when researchers Pengfei Li, Jianyi Yang, Mohammad A. Islam and Shaolei Ren, at the University of California, Riverside and the University of Texas at Arlington, posted a paper with a memorable title: "Making AI Less 'Thirsty'." At the time, no major AI company published per-query energy or water figures, so the team built a model from what was public: estimates of how much electricity a model used, data-centre efficiency figures reported by Microsoft, and the water intensity of electricity generation.

Their headline example was GPT-3, the 175-billion-parameter model behind the first wave of ChatGPT fame. Training it in Microsoft's United States data centres, they estimated, could directly evaporate about 700,000 litres of clean freshwater on site, with a total training water footprint of about 5.4 million litres once the water used to generate the electricity was included. Those are training numbers — the one-off cost of building the model — and they are large because training is a weeks-long industrial process running on thousands of specialised chips.

For everyday use, what engineers call inference, the paper's famous sentence said GPT-3 needed to "drink" a 500-millilitre bottle of water for roughly 10 to 50 medium-length responses, depending on when and where it was deployed. Read that slowly, because everything that followed depends on it: one bottle, shared across a conversation of dozens of answers. Divided out, that is about 10 to 50 millilitres per response. The paper's own United States average worked out to about 16.9 millilitres per request — roughly 2.2 millilitres of cooling water at the data centre plus about 14.7 millilitres associated with generating the electricity — or around 30 responses per bottle. The researchers were explicit that this was a modelled estimate built on assumptions, including an assumed energy use of about 4 watt-hours per request, not a meter reading taken from a live ChatGPT server.

The range itself was the point. A model running in a cool climate on efficient hardware powered by wind or solar has a very different water footprint from the same model running through a hot summer in a facility cooled by evaporation and powered by a thirsty thermal power plant. The authors wanted companies to disclose real numbers precisely because a single universal figure cannot exist. The internet, unfortunately, kept the bottle and dropped the range, the model name, the year and the method.

## The Email That Poured a Second Bottle

If the 2023 paper supplied the bottle, a newspaper graphic supplied the refill. In September 2024, *The Washington Post*, working with Shaolei Ren, estimated the resources used when GPT-4 generated an average 100-word email at an average American data centre. The calculation produced two striking figures: about 0.14 kilowatt-hours of electricity and about 519 millilitres of water — a little more than one standard bottle — under the headline "A bottle of water per email."

Note what that estimate was and was not. It was for a whole 100-word email, not a one-line question. It was for GPT-4 as modelled in 2024, not for whatever model answers you today. It counted both the water used to cool the data centre and the water associated with generating its electricity. And it was a calculation using the Riverside team's methodology, not a measurement inside an OpenAI facility; the Post itself noted that costs depend on a data centre's location and vary widely. The electricity figure tells the same story: 0.14 kilowatt-hours is 140 watt-hours, hundreds of times the energy later attributed to an ordinary text prompt, which shows how much heavier the modelled task and assumptions were.

None of those qualifications survived contact with social media. "A bottle per 100-word email, under one 2024 model of GPT-4" became "a bottle per email," then "a bottle per prompt," then the version now in circulation: a bottle for every question, full stop. Each retelling shaved off a condition, and each shaving multiplied the implied footprint. This is a familiar pattern in viral technology claims, and it is the same failure mode we have documented in other AI stories, from <a href="/blog/can-ai-detectors-tell-if-you-used-chatgpt-fact-check/">can AI detectors tell if you used ChatGPT</a> to <a href="/blog/does-using-chatgpt-make-you-dumber-fact-check/">does using ChatGPT make you dumber</a>: a real study or estimate exists, but the claim that spreads is a distorted descendant of it.

<picture>
<source srcset="/img/1454789548928-9efd52dc4031-1000.avif" type="image/avif">
<source srcset="/img/1454789548928-9efd52dc4031-700.webp" type="image/webp">
<img src="/img/1454789548928-9efd52dc4031-700.webp" alt="Earth seen from space, representing the global scale of data centre infrastructure" width="1000" height="563" loading="lazy" decoding="async">
</picture>
*The footprint of AI is a global infrastructure question; a single prompt is the smallest possible unit of it. Photo: self-hosted archive image.*

## What the Companies Now Say a Prompt Uses

For years the argument ran on estimates because the companies held the meters and published nothing. That changed in stages during 2025 and 2026, and the new figures — whatever their limits, which we will come to — are nowhere near a bottle per question.

The first datapoint came from OpenAI chief executive Sam Altman, who wrote in June 2025 that the average ChatGPT query used about 0.34 watt-hours of electricity and about 0.000085 gallons of water, roughly one-fifteenth of a teaspoon. Converted, that water figure is about 0.32 millilitres — meaning roughly 1,500 average queries per 500-millilitre bottle on his numbers. The comparison he offered for the electricity was an oven running for a little over one second, or a high-efficiency light bulb for a couple of minutes. The weakness was obvious and widely noted at the time: Altman published no methodology, did not define an "average query," and did not say what the water figure covered. A number you cannot check is a claim, not evidence.

Google went further two months later. In August 2025 it published a technical paper measuring the median Gemini Apps text prompt across its serving fleet, using May 2025 data. The median prompt, Google reported, used 0.24 watt-hours of energy, emitted 0.03 grams of carbon dioxide equivalent, and consumed 0.26 millilitres of water — about five drops. That energy figure was deliberately comprehensive by the standards of earlier estimates: it included the AI accelerators while working, the host processors and memory, machines kept idle and ready for traffic spikes, and data-centre overhead such as cooling and power delivery. Google also reported that median energy per prompt had fallen 33-fold over the preceding year as models and utilisation improved, a reminder that any per-prompt figure is a snapshot of a moving target.

Google's number drew criticism too, and fairly. It covered text prompts in the Gemini app, not image or video generation or deep-research tasks. It excluded training, networking outside the data centre and the user's own device. Its water figure counted cooling water at the data centre, not the water used at power plants to generate the electricity — an omission Shaolei Ren himself criticised, arguing it spread the wrong message. And Google's own footnote said the data had not been verified by an independent third party.

OpenAI then published its own measurement study in December 2026, covering real ChatGPT and Codex traffic from July 2026 sampled from just over a quarter of its inference capacity. Its median query used 0.33 watt-hours of electricity, 0.002 millilitres of water at the data centre — a drop about the size of a sesame seed, in the company's comparison — and 0.91 millilitres at power plants for its United States sites. The average query, pulled upward by a long tail of heavy tasks such as extended coding runs, used 2.9 watt-hours, 0.97 millilitres at the data centre and about 11 millilitres at power plants: roughly 12 millilitres in total, or about 40 average queries per bottle. The study excluded training, API traffic, chip manufacturing and building data centres, its power-plant figures covered United States sites only, and an outside expert reviewed the method rather than auditing the raw data.

Even taking the least flattering of these modern numbers — OpenAI's own average including power-plant water — a bottle covers about forty queries, which lands squarely inside the 10-to-50 range the Riverside researchers estimated back in 2023. The original paper and the company's later measurement are not the enemies the meme makes them out to be; they roughly agree. What neither supports is a bottle per question.

## The Numbers Side by Side

Because the argument is really about what each figure counts, the honest way to present the evidence is in a table. Every row below is a real published estimate; the differences come from the model, the year, the task and, above all, the boundary drawn around "water use."

| Estimate | Task counted | Water per task | Power-plant water included? |
| --- | --- | --- | --- |
| Li et al., UC Riverside (2023, revised 2025) | One medium-length GPT-3 response, US average | About 16.9 mL (2.2 mL on site + 14.7 mL off site) | Yes |
| Washington Post with UC Riverside (Sep 2024) | One 100-word email from GPT-4 | About 519 mL | Yes |
| Sam Altman, OpenAI (Jun 2025) | "Average" ChatGPT query, method not published | About 0.32 mL | Not stated |
| Google (Aug 2025) | Median Gemini Apps text prompt | 0.26 mL (about five drops) | No, cooling only |
| OpenAI measurement (Dec 2026) | Median ChatGPT/Codex query, Jul 2026 | 0.002 mL at data centre + 0.91 mL at power plants (US) | Yes, reported separately |
| OpenAI measurement (Dec 2026) | Average ChatGPT/Codex query, Jul 2026 | 0.97 mL at data centre + about 11 mL at power plants (US) | Yes, reported separately |
| The viral claim | Every single question | 500 mL | Unspecified |

Two lessons fall out of that table. First, the only figure anywhere near a bottle is the 2024 email estimate, a deliberately heavy task under older assumptions. Second, the spread among the rest is not evidence that somebody is lying; it is evidence that "how much water does a prompt use" is an incomplete question until you specify the model, the task length, the data centre, the cooling system, the power source and whether power-plant water counts. Anyone quoting a single number without those conditions is quoting a slogan.


## Why the Estimates Differ So Wildly

It is worth understanding the machinery behind the disagreement, because the same confusion powers most environmental claims about AI. A data centre uses water in two main ways. The first is direct: servers turn almost all the electricity they consume into heat, and that heat has to go somewhere. Some facilities reject it with air and fans, using almost no water but more electricity, especially in hot weather. Others use evaporative cooling, essentially sweating on an industrial scale: water evaporates, carries heat away, and does not come back down the drain. Newer designs push liquid coolant directly to the chips in sealed loops, which can cut operational water use dramatically, in some cases to near zero for cooling.

The second way is indirect, and it is usually the bigger one. Generating electricity often consumes water, particularly at thermal power plants that boil water to spin turbines and then cool the steam. In the Riverside paper's United States average, off-site water for electricity was roughly seven times the on-site cooling water. That is why Google's cooling-only figure of 0.26 millilitres and OpenAI's power-plant-inclusive average of about 12 millilitres can both be honestly derived and still differ by a factor of nearly fifty: they are measuring different slices of the same system.

Two further distinctions matter. Water withdrawal is everything a site takes in; water consumption is the part that does not return, usually because it evaporated. Withdrawal figures can be several times consumption figures for the same facility, and headlines rarely say which one they mean. And water is local in a way carbon is not. A litre evaporated in a water-stressed basin during a drought is a different event from a litre used where water is abundant, which is why researchers keep insisting on location and season, and why a global per-prompt average, however carefully measured, cannot answer the question a community next to a proposed data centre actually asks.

Task type matters just as much. The figures above are for text. A short factual question, a long document summary, a reasoning model thinking for minutes, an image generation, a video generation and an autonomous coding agent running for an hour are all "a prompt" in casual speech, but their energy use can differ by orders of magnitude; studies of reasoning and agent requests have found energy use many times that of a plain query, and water use rises with energy. OpenAI's own median-versus-average gap — 0.33 watt-hours at the median against 2.9 on average — is the statistical shadow of that long tail. So the careful statement is not "AI prompts use X water" but "a typical short text prompt uses a small fraction of a millilitre at the data centre and around a millilitre including power generation, while heavy tasks use far more, and none of the published measurements supports half a litre for an ordinary question."

<picture>
<source srcset="/img/1447433589675-4aaa569f3e05-1000.avif" type="image/avif">
<source srcset="/img/1447433589675-4aaa569f3e05-700.webp" type="image/webp">
<img src="/img/1447433589675-4aaa569f3e05-700.webp" alt="A landscape under a wide sky, representing the local environments where data centres draw water and power" width="1000" height="563" loading="lazy" decoding="async">
</picture>
*Water impacts are local: where a facility sits, and what powers it, matters more than any global average. Photo: self-hosted archive image.*

## The Part the Meme Gets Right

Debunking the bottle-per-question version should not be mistaken for declaring AI's footprint trivial. Multiply even a millilitre by billions of queries and the total is substantial, and the industry's aggregate numbers are genuinely large. The International Energy Agency estimated that water consumption linked to the world's data centres totalled about 885 billion litres in 2025, counting direct cooling, water used in generating their electricity, semiconductor manufacturing and fuel supply; only about 240 billion litres of that was used directly inside data centres, with nearly 40 percent linked to electricity generation. The same agency estimates roughly 30 percent of existing and planned data-centre capacity sits in areas of high water stress. Those are the numbers that should drive policy, and they are quite dramatic enough without inventing a bottle per chat.

There are also real gaps in the company figures. Training is excluded from every per-prompt number cited here, yet training a frontier model is an industrial-scale event; OpenAI's December 2026 study offered one benchmark suggesting training represented about 2.43 watt-hours per query served to date for a flagship model, comparable to the average query itself. Chip manufacturing, building construction, networking and the user's device sit outside the boundary too. Company figures are self-reported, samples are partial, and methods differ enough that cross-company comparisons remain shaky. The researchers who produced the original bottle estimate were asking for transparency, and that request is still only partly answered.

It is also fair to note the direction of travel cuts both ways. Efficiency per prompt has improved dramatically — Google's reported 33-fold drop in median energy in a year is the extreme example — but total usage has grown faster, and heavier reasoning and agent workloads push average energy per request up even as simple prompts get cheaper. Anyone who tells you the footprint question is settled, in either direction, is selling something. What is settled is narrower: the specific viral claim does not survive contact with its own sources. For a related example of a real risk inflated by retelling, see our check of <a href="/blog/can-scammers-clone-your-voice-from-a-few-seconds-of-audio-fact-check/">can scammers clone your voice from a few seconds of audio</a>, where the underlying warning was justified and the details still mattered.

## How to Read the Next AI Footprint Claim

The bottle story is a useful training exercise, because new versions of it arrive every few months with a different unit attached — a hamburger, a shower, a flight, a phone charge. Five questions defuse most of them. What task was counted: a one-line question, a 100-word email, an image, an hour of agent work? Which model and which year, given how fast efficiency changes? What boundary was drawn: cooling water only, or power-plant water as well, and is training in or out? Is the figure a median, an average dragged up by heavy users, or a modelled scenario? And is it a measurement, a company claim without a method, or an outside estimate built on assumptions?

Apply those questions here and the claim collapses at the first step. The 2023 source counted 10 to 50 medium-length responses per bottle. The 2024 source counted one 100-word email. The 2025 and 2026 company figures count typical text prompts at well under a millilitre at the data centre, and OpenAI's power-plant-inclusive average still works out to roughly forty queries per bottle. There is no published estimate, from critics or companies, under which an ordinary question empties a 500-millilitre bottle. To reach a bottle for a single interaction you would need an exceptionally heavy task, an inefficient facility, a thirsty power source and a boundary that counts everything — a worst-case scenario, not a description of asking a chatbot for a recipe.

None of this makes your individual choices meaningless; it relocates them. Using a smaller model for simple tasks, avoiding needless image and video generation, and preferring services that disclose their energy and water data are all reasonable. But the leverage sits mostly with the companies choosing where to build, how to cool and what power to buy, and with regulators deciding what must be disclosed. Guilt over a phantom bottle is a poor substitute for that scrutiny.

## The Verdict

**False.** ChatGPT does not use a bottle of water for every question. The bottle comes from 2023 research estimating one 500-millilitre bottle for roughly 10 to 50 medium-length GPT-3 responses — about 10 to 50 millilitres each, with a United States average near 16.9 millilitres including power-plant water — and from a separate 2024 estimate of about 519 millilitres for one 100-word GPT-4 email. Newer company measurements put a typical text prompt far lower: about 0.32 millilitres on Sam Altman's unpublished-method figure, 0.26 millilitres of cooling water for Google's median Gemini prompt, and, in OpenAI's December 2026 measurement, a median of 0.002 millilitres at the data centre plus 0.91 millilitres at power plants, with an average of roughly 12 millilitres all-in — about forty average queries per bottle.

The honest caveats do not rescue the claim. Company figures are self-reported and exclude training and manufacturing; heavy reasoning, image, video and agent tasks use far more than a median text prompt; and data centres in aggregate consumed hundreds of billions of litres in 2025, with much capacity in water-stressed regions. All of that deserves attention. But the sentence as it circulates — a bottle for every question — misstates its own sources by one to three orders of magnitude. The next time it crosses your feed, the accurate reply is also the short one: the bottle was always shared by dozens of answers, and the real argument is about the totals, the locations and the disclosure, not about your last question.

<picture>
<source srcset="/img/1465101162946-4377e57745c3-1000.avif" type="image/avif">
<source srcset="/img/1465101162946-4377e57745c3-700.webp" type="image/webp">
<img src="/img/1465101162946-4377e57745c3-700.webp" alt="Stars and deep space, a reminder of the scale at which infrastructure statistics should be read" width="1000" height="563" loading="lazy" decoding="async">
</picture>
*Big systems deserve big, accurate numbers — not small ones multiplied by a meme. Photo: self-hosted archive image.*

## Sources

- [Li, Yang, Islam and Ren: Making AI Less "Thirsty" — Uncovering and Addressing the Secret Water Footprint of AI Models (arXiv)](https://arxiv.org/abs/2304.03271v1)
- [Google: Measuring the environmental impact of delivering AI at Google Scale (technical paper, August 2025)](https://services.google.com/fh/files/misc/measuring_the_environmental_impact_of_delivering_ai_at_google_scale.pdf)
- [Data Center Dynamics: Sam Altman says ChatGPT queries consume 0.34 watt-hours and 0.000085 gallons of water](https://www.datacenterdynamics.com/en/news/sam-altman-chatgpt-queries-consume-034-watt-hours-of-electricity-and-0000085-gallons-of-water/)
- [Silicon Canals: ChatGPT's 500ml-of-water claim came from one modelled GPT-3 scenario, not a universal figure](https://siliconcanals.com/chatgpt-water-use-claim-context/)
