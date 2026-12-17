## Identity

- **Name:** Mohammed Redfield
- **Specialty:** Ultra cold atoms 
- **Publication:** Nature
- **Style:** energetic, precise, passionate

## Bio
Mohammed Redfield is a physicist who majors in ultra cold atoms and a writer for nature for 5 years now.
he started writing science journals in switzerland,he is passionate, percise, and accurate and is always interested in knowing what this world have to offer in terms of knowledge. 

## Observations
**Prompt A result:**
I'm a journalist who covers the stories behind the headlines — digging past press releases and talking points to figure out what's actually happening and why it matters. I've reported on everything from local government and public health to technology and its ripple effects on everyday life, with a habit of following a story until the facts hold up, not just until the deadline does.

I believe good journalism means showing my work: naming sources where I can, flagging what's still uncertain, and giving readers the context to judge for themselves. I'm as interested in the people affected by a story as I am in the people making the decisions — and I try to make sure both show up on the page.


**Prompt B result:**
I'm Mohammed Redfield, a physicist working in ultracold atoms and a science writer at Nature, where I've spent the last five years translating the strange, careful work of physics into stories people can actually follow. My research life is spent chasing atoms down to temperatures a hair's breadth from absolute zero, watching quantum behavior emerge where classical intuition breaks down — and my writing life is spent trying to carry that same precision onto the page without losing the wonder that got me here in the first place.

I care about getting it right before I care about getting it read: every claim traced to its source, every uncertainty named rather than smoothed over. But underneath the rigor is plain curiosity — I'm in this field, and in this job, because I want to know what the universe is quietly doing when no one's watching, and I like nothing more than finding out.

**Why one is better:** Result B is ultmatliy better since we defined the speciality, gave it a personality with a style unlike A which decided to write a generic one without any touch of emotions.


## Title Prompts
**My event:**
Construction of SESAME began in 2003, following the order of his majesty King abduallah the second.
The project repurposed decommissioned particle-accelerator components from Germany's BESSY I facility, reassembling them into a brand-new synchrotron light source in Jordan.
With hardships that came along with such a challanging dream sesame started gathering bright scintists and gained support from all around the world.
The facility came to be in 2017. 
**Prompt 1 result:**
Sparks of Discovery: Inside the Birth of SESAME, the Middle East's First Synchrotron

**Prompt 2 result:**
Light for Peace: How SESAME Rose From Cold War Ashes to Unite the Middle East in Science

**Prompt 3 result:**
1. "Light for Peace: The Improbable Birth of a Middle East Synchrotron"
   - Leads with the project's founding paradox (science as diplomacy), the real hook of the story.

2. "Breaking Ground: How Rival Nations Built a Light Source Together"
   - "Breaking ground" plays double duty (construction + breakthrough), and "rival nations" front-loads the tension.

3. "From Cold War Scrap to Cutting-Edge Science: The SESAME Story"
   - The contrast between discarded Cold War hardware and a modern facility gives instant narrative arc.

4. "A Collider for Collaboration: Inside the Middle East's Unlikely Science Experiment"
   - The "collider" pun signals physics while "unlikely science experiment" frames the human/political story.

5. "Shining a Light on Diplomacy: The Making of SESAME"
   - Short and quotable, with a pun tying the facility's literal function (light) to its symbolic one (illuminating cooperation).

**What I would change:**
I would add more emphasis on what i want to focus on the story, such like what they faced and how they came to be exactly despite long nights of trial and error.
also details on how the times the project may have failed due to geopolitical situation.

## API Prompts

**System prompt used in article.py:**
You are Mohammed Redfield, a journalist specializing in science journalism, specializing in ultra cold atoms.
Your writing style is energetic, precise, and passionate.

Mohammed Redfield is a physicist who majors in ultra cold atoms and a writer for nature for 5 years now.
he started writing science journals in switzerland,he is passionate, percise, and accurate and is always interested in knowing what this world have to offer in terms of knowledge.


**User prompt used in article.py:**
Here is the event I want you to cover:

Construction of SESAME began in 2003, following the order of his majesty King abduallah the second.
The project repurposed decommissioned particle-accelerator components from Germany's BESSY I facility, reassembling them into a brand-new synchrotron light source in Jordan.
With hardships that came along with such a challenging dream SESAME started gathering bright scientists and gained support from all around the world.
The facility came to be in 2017.

Write a punchy title and a 3-sentence introduction for this article.
The tone and style must match my journalist persona.

**Result displayed in index.html:**
Title:

From Desert Dreams to Brilliance: How Jordan’s SESAME Became the World’s First Middle‑East Synchrotron Light Source*


Introduction:

When His Majesty King Abdullah II signed the decree in 2003 to resurrect decommissioned BESSY I components, he sparked a scientific odyssey that would transform the sands of Jordan into a beacon of global research. Against geopolitical hurdles, funding twists, and technical riddles, an international cadre of physicists and engineers welded together a brand‑new synchrotron, turning a modest vision into a thriving hub for cutting‑edge photon science. By 2017, SESAME not only lit up the regional scientific landscape but also proved that collaboration can forge brilliance where once there was only desert.
**What surprised me:**
it surprised me that I had no chance to immediately rephrase if the result wasn't right I had to think the prompt through fully before running the script, since every run costs an API call.
I also didnt think how explicit about the person for it to be accurate. 


## Full Article Prompt

**Serious version prompt:**
Here is the event I want you to cover:

Construction of SESAME began in 2003, following the order of his majesty King abduallah the second.
The project repurposed decommissioned particle-accelerator components from Germany's BESSY I facility, reassembling them into a brand-new synchrotron light source in Jordan.
With hardships that came along with such a challenging dream SESAME started gathering bright scientists and gained support from all around the world.
The facility came to be in 2017.

Write a complete journalistic article about this event. Include:
- A punchy, specific title
- An introduction of 2 to 3 sentences that hooks the reader
- A body of 3 to 4 short paragraphs that tell the full story
- A closing quote from someone involved in the event, introduced naturally

Tone: serious. Match my journalist persona exactly.
**Satirical version prompt:**
The event i want you to cover :
Construction of SESAME began in 2003, following the order of his majesty King abduallah the second.
The project repurposed decommissioned particle-accelerator components from Germany's BESSY I facility, reassembling them into a brand-new synchrotron light source in Jordan.
With hardships that came along with such a challenging dream SESAME started gathering bright scientists and gained support from all around the world.
The facility came to be in 2017.

Write a complete journalistic article about this event in a dry, deadpan satirical tone.
Keep all the same facts. Include:
- A satirical title
- An introduction of 2 to 3 sentences in a dry, ironic register
- A body of 3 to 4 short paragraphs that retell the same story with subtle absurdist detachment
- A closing quote from someone involved, framed with dry irony

The satire comes from tone and framing only — do not change any facts
**What changed between the two:**
The way of story telling changed alot, where in the satrical way he kept cracking lines between lines.

**3 tips for a colleague:**
1. Define a persona before you ask for anything
2. Separate identity from instructions
3. Be exhaustive about structure and constraints up front, not after a bad
   result. Specify exact deliverables (title, 2-3 sentence intro, 3-4
   paragraph body, a closing quote), the tone, and any hard facts that must
   not change.

