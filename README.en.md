# Jensen Huang’s 24-Second Hearing Exchange | High-Stakes Communication Coach

[简体中文](./README.md) · **English**

<img src="assets/jensen-huang.png" width="112" height="112" alt="Portrait of Jensen Huang">

A Codex skill for answering hard questions under pressure. Give it the toughest question you expect from a reporter, client, or manager. It can draft a response you can say out loud or play the other side and make you answer three rounds of questions yourself.

## What can you learn from those 24 seconds?

Part of what makes Jensen Huang’s hearing exchange worth studying is the order in which he answers. Start with the first sentence.

At a U.S. Senate hearing on December 3, 2026, Senator Raphael Warnock brought up NVIDIA’s donation, Huang’s dealings with the president, and the president’s support for Huang’s reinstatement. He then asked whether the company had donated $25 million to build the ballroom. Huang opened by confirming the amount. That gave viewers a direct answer before he explained how he saw the contribution. [Transcript published by Senator Warnock’s office](https://www.warnock.senate.gov/newsroom/press-releases/one-set-of-rules-for-billionaires-another-set-for-everybody-else-warnock-slams-nvidia-ceo-over-financial-contributions-and-ties-to-trump-administration/)

Warnock framed the ballroom as Trump’s project. Huang spoke about the White House as a public symbol. As Warnock interjected that time was limited, Huang finished his thought about contributing to improvements at the White House for the American people. At that point he had one thought left to finish. That made it easier to land the sentence over the interruption. [PBS NewsHour hearing clip](https://www.youtube.com/watch?v=Yc46-K5JcOc)

Warnock then said he disagreed and continued questioning Huang. The exchange offers three things to practice: answer what you can verify, explain it in your own words, and stop once you’ve made your point. Whether a donation affected a decision is a question of evidence. The exercise begins at the next question, when the other person has heard your prepared answer and still wants more. [Full exchange](https://www.warnock.senate.gov/newsroom/press-releases/one-set-of-rules-for-billionaires-another-set-for-everybody-else-warnock-slams-nvidia-ceo-over-financial-contributions-and-ties-to-trump-administration/)

## How to use it

**Use the War Room when you need a response to deliver.** Share the question as it was asked, the facts you’ve verified, and the decisions you can make yourself. The coach flags what needs a direct answer and where evidence is missing. It drafts two short spoken responses, one for public questioning and one for negotiation. You can also rehearse a brief reply to an interruption. The original Chinese format uses 70–100 characters per draft, with 24 seconds as a speaking target. For an English draft, ask for about 24 seconds at your own speaking pace.

**Use the pressure drill to find out where your answer breaks down.** Start with `/practice` and tell the coach who to play and what you find hardest to answer. You answer one question at a time. The coach picks something in your answer to follow up on. After three rounds, you get a line-by-line debrief. Type `复盘` to debrief early or `重练` to retry a question after the debrief. The coach asks it again in the same role and compares what you said the two times. Add “Run this drill in English” if you want the conversation in English.

## Practice scenarios

These six fictional excerpts show the kinds of exchanges you can rehearse. The bold role is played by the coach. Under each exchange is a prompt you can paste into a Codex chat with the skill active.

### 1. Crisis response | Is 4 p.m. the update or the refund?

Some paid orders are missing from a payment platform’s order list. The operations lead can post a reconciliation update at 4 p.m. Duplicate charges are still being checked.

> **Reporter** — People have paid and can’t see their orders. Can you get their money back by four?  
> Operations lead — We’ll have an answer for everyone by four.  
> **Reporter** — We’re live. When you say “an answer,” do you mean the money will be back in their accounts by four?  
> Operations lead — Four is when we’ll post our progress. We’ve confirmed that some orders aren’t displaying, and we’re still checking for duplicate charges. If you’ve already paid, hold off on trying again and check the status page at four.

**Start the drill** · `/practice Run this drill in English. You’re a live TV reporter. Some paid orders aren’t showing, and duplicate charges are unconfirmed. I can update the status page at 4 p.m. Ask me when refunds will arrive, then press me on my answer.`

### 2. Price negotiation | The buyer puts down their pen

The buyer wants a 20% cut. The sales rep can change the on-site schedule. A manager approves discounts.

> **Buyer** — Take 20% off and keep the same on-site coverage. Can we sign today?  
> Sales rep — I can’t sign off on that discount for the current scope. If you need us on-site for launch week and can move to remote support afterward, I can quote that scope.  
> **Buyer** — (Puts down the pen and looks at the quote, waiting.)  
> Sales rep — (Pauses.) When do you most need someone there in person, launch week or each month-end close?  
> **Buyer** — Month-end. If a remote fix takes until the next day, finance can’t close the books.  
> Sales rep — I’ll price on-site coverage at month-end first and spell out the remote response terms for the other days so you can compare.

**Start the drill** · `/practice Run this drill in English. You’re a buyer asking for a 20% cut. I can change on-site coverage, and discounts need approval. After my first response to your offer, use silence once to put pressure on me.`

### 3. Board questioning | Is “we’d try it again” enough to approve a budget?

Three of ten pilot customers renewed. Follow-up with the other seven is incomplete. The board has to decide whether to fund expansion.

> **Board member** — Three out of ten stayed. Why are we still talking about expansion?  
> Project lead — I’d use our current budget to follow up. If any customers are willing to try it again, we can consider additional funding.  
> **Board member** — Does “maybe we can work together someday” count as willing to try it again?  
> Project lead — For a funding decision, I’d record who agrees to a trial date and who will sign off on the results. I’ll bring back that list with the cost. My recommendation today is to defer expansion.

**Start the drill** · `/practice Run this drill in English. You’re a board member reviewing a budget. Three of ten pilot customers renewed, and seven follow-ups are still outstanding. I can make a recommendation. Open by asking whether to approve it today, then ask what evidence would change my recommendation.`

### 4. Project retrospective | Retry the question that made you shift blame

The release was three days late. QA submitted its report a day late, and a requirements change happened the same week. The impact of the change is still unverified.

> **Facilitator** — Of the three days we lost, what can you confirm was QA’s responsibility?  
> QA lead, first attempt — Our report was late, sure, but the requirements kept changing.  
> **Coach, in the debrief** — You brought up changing requirements without a record showing they slowed the release. In your next answer, start with the specific mistake you can own.  
> User — 重练  
> **Facilitator** — Of the three days we lost, what can you confirm was QA’s responsibility?  
> QA lead, second attempt — The report was a day late, and I didn’t warn the release lead in advance. Those two things are on me. We’d need to check the release records to confirm how many days they added.  
> **Coach** — Your first answer pointed to changing requirements. Your second named the late report and the missing warning. Both can be checked against the record.

**Start the drill** · `/practice Run this drill in English. Facilitate a retrospective for a release that was three days late. QA’s report was a day late, I didn’t warn anyone beforehand, and we haven’t confirmed the impact of the requirements change. Ask what I can take responsibility for. After the debrief, I want to retry that question.`

### 5. Public hearing | Ten seconds left to answer the rider

The transit operator surveyed riders during the day before changing a bus route. Its representative can arrange an early-morning survey. A review panel decides whether to change the route back.

> **Rider** — I take the 5:30 bus. Before you changed the route, did anyone come out at that hour?  
> Transit representative — We gathered input along the route and took peak service into account…  
> **Rider** — You have ten seconds. Did you go out for the 5:30 bus?  
> Transit representative — No. On Monday I can send someone on the first bus to time the transfer and bring that data to the review panel.

**Start the drill** · `/practice Run this drill in English. You’re a rider at a public hearing who takes the first bus. We only surveyed daytime riders. I can arrange a Monday ride-along, and the panel decides on route changes. If my reply gets long, tell me I have ten seconds left.`

### 6. Customer complaint | Will I have to take another half-day off?

A delivery missed its window. The support rep can check slots, arrange a callback, and file a compensation request. An evening slot and the compensation amount are both unconfirmed.

> **Customer** — I took half a day off. How much are you paying me, and do I have to wait again tomorrow?  
> Support rep — A reviewer has to approve the amount. I can open a case for you now.  
> **Customer** — You keep talking about a case. Do I need to take tomorrow off?  
> Support rep — There’s no delivery booked for tomorrow, so hold off on taking leave. What time can I call you? I’ll check evening slots and call you to confirm one before we schedule it.

**Start the drill** · `/practice Run this drill in English. You’re a customer who waited half a day for a missed delivery. I can check slots, arrange a callback, and submit a compensation request. You chiefly want to know whether you have to take time off again. Ask again if I only explain the compensation process.`

## Practice design references

- **Retrying one question** draws on The Human Layer’s approach to replaying a difficult moment. This skill repeats the original question in the same role, then compares the user’s own answers. [The Human Layer](https://github.com/promptmetrics/coach-skill)
- **Trading terms and practicing silence** draws on Negotiation Coach. The buyer can wait and the seller can pause. The debrief examines what the seller got back for any concession. [Negotiation Coach](https://github.com/glebourd/negotiation-coach-skill)
- **First response in a crisis** draws on the Public Relations Skill’s treatment of verified facts and follow-up updates. The payments exercise tests whether the speaker can distinguish a progress update from a resolution date. [Public Relations Skill](https://github.com/coreyhaines31/marketingskills/blob/main/skills/public-relations/SKILL.md)
- **Roles and follow-up questions** draw on Negotiation Platform’s distinct roles and Mock Interview’s follow-ups based on the previous answer. [Negotiation Platform](https://github.com/RajWorking/Negotiation-Platform) · [Mock Interview](https://github.com/reactive-resume/skills/blob/main/skills/mock-interview/SKILL.md)

## Use in Codex

Clone the repository into your personal skills directory. Start a new chat and enter `$huang-24s-hearing-coach`.

```sh
git clone https://github.com/zhenbai123/huang-24s-hearing-coach.git ~/.codex/skills/huang-24s-hearing-coach
```

Portrait by the Office of the President, Taiwan, taken November 9, 2023. The project uses a cropped and resized copy. [Original photo and credit](https://commons.wikimedia.org/wiki/File:Jensen_Huang_20231109_%28cropped2%29.jpg) · [CC BY 2.0 license](https://creativecommons.org/licenses/by/2.0/)
