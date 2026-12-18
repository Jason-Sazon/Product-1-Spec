# Product-1-Spec
# [Product Name]

> One line: what this is and who it's for (hint: it's for you).

**Author:** [Jason Acosta] · **Course:** CMP 464/343 Product 1 · **Last updated:** [date]

---

## 1. About Me (the User)

*Who am I in the context of this problem? What roles am I playing (student, employee, parent, athlete, gamer…)?*

I am an employee, I do mall security in this job. We are responsible for drafting incident reports and keeping track of anything that happens during the shift. 

**The last 3 times this happened:**
*Real, recent moments. For each: when and where, what went wrong, what it cost, what you did.*

Lots of people, including me, may not be proficient in writing the best kind of reports so we may not be efficient in proper tone or objectively writing what the report needs to be about.

1. Once a month Lack of information when an incident happens the bosses don't always get a full picture of what happened. (missing camera numbers or badge numbers) cost time really since they would have to wait for us to tell them which cameras were used.
2. Multiple times a month there was a time where we couldn't formulate the incident into an effective sentence which involved a language barrier between the parties involved. This happens quite often really this also costs time and quality of the report.
3. Many times when many of me and other security guards were uncertain of what needed to go into this report so we kept taking a lot more time to make sure we got everything. 

**What it costs me:**
*Be specific. How often, how much?*

- ⏱️ Time: could take an extra 10-40 mins depending on how much the information is needed.
- 💸 Money: None
- 🔋 Energy: time consuming means more energy spent into making a proper report.
- 🙂 Joy: Makes things more stressful and worrisome when trying to make the best report.

---

## 2. Problem Statement

**Gut check:**

> I need **[X]** because **[Y]**.

I need a way to make writing a report more simpler for me and others because it's time consuming and the accuracy and importance of it is needed for court evidence if needed.

**Five Whys:**
1. Lots of information can be written but not all of it is needed or clear for the report
2. Language barriers for some people can make writing or getting information for a report difficult.
3. Human error sometimes we forget the key things or are uncertain about what to add.
4. Puts pressure on the people who need to translate or write the report because of the language barrier.
5. The quality of information is lost.

**Problem statement:**

> **When** [a specific moment that keeps happening],
> **I struggle to** [what goes wrong],
> **which costs me** [time / money / energy / joy, with numbers if you can].
> **This happens because** [root cause].
> **Right now I** [what I do today], **but** [why it falls short].

When an incident occurs lots of the guards may have trouble wording the information into a proper report whether that's because of a language barrier or they don't know what to write or how to write it. This costs me time and energy and becomes a very stressful experience. This happens because we are uncertain about what to add and don't always have the chance to write a report with everything that is needed. Right now we check with each other, have coworkers look over the report to see if it has what we need and have someone who can translate if there's any language barriers going on. But this can take too long an extra 10-40 mins and there's times where we are unsure about what's missing or what needs to be added as well as nobody that could translate when needed.

**I'll know this is solved when:** [something I could observe changing]

MVP: I'll know this is solved when a car accident report takes at most 10 minutes (about 20 minutes now) and includes every required item for its incident type. 
Later: I'll also know it's solved when the report is written in a professional tone with objective phrasing.

*Check: none of these words appear: app, website, platform, dashboard, tool, AI, track, automate, notify, feature.*

---

## 3. Existing Solutions

| What I use or tried | What it does well | Why it falls short *for me* |

What I have used is AI to try and make sure the proper tone and grammar is used. - helps set a professional tone but doesn't know how to write it in a way that will specify my needs. Which are the requirements that need to be in the report such as camera numbers, badge numbers or any important details that we may have overlooked.
Google translate to help with communication between others. Helps with quick translations but if I need a lot of information this is very time consuming. The constant back and forth and not getting promising answers from google translate.
We used coworker review to help with the reports but there were times where even other workers got stuck in figuring out if the report was complete.

**The gap:** *In one sentence, what's still missing for me?*

Nothing I use today checks my report against what it needs, so I can't tell if I'm missing something required (like a camera or badge number) or including things that don't belong. And when a language barrier gets in the way, I depend on a translator who may not be available, or on slow back-and-forth translation. Both add an extra 10-40 minutes and leave me unsure the report is complete and objective.

---

## 4. Features & Benefits

*Every feature should move me toward my "solved when" line.*

| Feature (what it does) | Benefit (how my life gets better) | MVP or Later? |
MVP: Checklist for what should be in a report if needed, such as camera numbers, badge numbers, etc. an actual list will come from experience. - this helps me reduce the number of things I miss.
Later: Flagging anything that may not need to be included this could be opinions or non objective information 
Later: A feature for professional tone checks and objective phrasing. 
Later: An automatic translator allows for use with languages other than english that can then be turned into english. - I use less time trying to make sense of others with a language barrier. 

**MVP (2–3 features):** *The skateboard: the smallest version I'd actually use.*
- checking off a list of requirements that should be in a report. There should be a checklist for different kinds of reports (car accident, physical altercation, medical emergency). -  this helps because it answers some of the uncertainty behind what I could be missing when making reports.

Checklist feature: Before scanning, the checker asks me a few yes/no questions about what happened, such as whether anyone was injured, whether police came, and whether medical help was needed. It then checks my text only for the items that apply to this incident. 

Car Accident Example:
Always checked: names of the parties, license plate, badge number, camera number, what I and the other guards did
Only checked if I answer yes: injuries, police response, medical assistance offered (and by whom), who was notified 
The checker looks for a label phrase in my text, such as "license plate is..." or "here is the license plate," followed by what I typed. It does the same for badge numbers (for example, "badge number is..."), and for each other item with a label. An item counts as found when its label is present and something follows it. 
When the checker can't find an item, it shows a message naming what's missing, for example "No license plate found," so I can check whether I forgot it or it doesn't apply. 
The page gives me a template with the label phrases already in it (for example, "License plate is:" and "Badge number is:"). I fill in the details after each label, and the checker looks for those labels followed by something I typed. 


**Later:**
- flagging for certain words and tone that's opinion based or non objective phrasing and converting it into professional tone and objective phrasing. 
-some form of translator to be able to convert from one language to English. This can be used by a coworker or even a 3rd party when we need to have them write their own side of things. - saves time and reduces pressure on others trying to understand or translate.

**Not doing:** *Things I'm deliberately leaving out.*
Improving the translator's accuracy beyond what an existing translation service gives me. I don't plan to work on this, even though the translator itself is in "Later" and I expect to include it eventually. 

---

## 5. Tech Stack

### Front end
- **Surface:** [CLI / Web / Mobile / Cross-platform / Chat]
Web 
- **Tools:** [e.g., Next.js, Python, Expo]
Some javascript, dont personally have skills in html or css.
- **Why:** *How does this fit where and when I have the problem?*
Web works because we can open our phones and start to work on the report or for the people in the office they can start on it from a desktop computer.


### Back end
| Piece | Choice | Why |

Server / API - None for the MVP, a checklist can be done in the browser. If I add the AI or the translator then I could use a server.
Data storage - No need for this we dont need to store any reports here we just use it as a means to help create the report.

Outside services (optional)  - AI Language Model. (Used in Later)

Hosting / deploy - github pages - The product is already in a GitHub repo and is only static files (HTML, CSS, JavaScript), so Pages can serve it without a server. | 




## 6. Open Questions

*What am I still unsure about? What do I need to figure out or test first?*

When I fill in the template, does the checker flag items correctly? What happens if a label is deleted or left empty, or if I write extra details outside the labels? 
Certain things would be harder to detect than others because of the multiple different possible answers 
Does the template plus the checker actually get a car accident report under 10 minutes, compared with about 20 now? 
What are the checklist items for a physical altercation and a medical emergency? 
Permissions to use this in a workplace
