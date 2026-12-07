# Appendix. Supplementary technical materials

> Supplementary technical materials for the article *Marrying rule-based and generative AI for CSCL-oriented learning design*, International Journal of Computer-Supported Collaborative Learning (2026), https://doi.org/10.1007/s11412-026-09498-3. This repository contains only the appendix; it holds no data or code.


## A. System prompts
The three generative instances share a common system instruction and differ only in a short role line and the opening user turn. They are prototype prompts, lightly iterated, and use no retrieval or embedded literature.

Shared system instruction:

> You are an expert pedagogical consultant specialising in collaborative learning design using the four-dimension framework (Tasks, Teams, Time, Technology).  
> \[Language: respond in English or Italian, matching the interface.\]  
> Style: be concise and conversational; use short paragraphs; focus on the most impactful insights; avoid heavy formatting.  
> Project metadata: name, level, context, goals, content. \[from the save file\]  
> Design rules: a statement of the rule categories (Task-Team and Task-Technology combinations; Team-Technology restrictions; adjacent-technology compatibility; task prerequisites; special rules). See note below.  
> Design structure: the board, listed as week -\> slot -\> card.

Role line appended per instance:

> **Feedback.** Analyse the design; check it against the design-compliance rules above and report any violations clearly, then highlight strengths and risks.
> 
> **Ideas.** Suggest 1-3 concrete improvements using the available cards (a list of valid cards is supplied); keep rationales short and do not invent cards.
> 
> **Inclusion.** Review the design for inclusiveness and give practical, bite-sized advice based on the context (the inclusion tips of the placed cards are supplied).

Opening user turn (English; Italian equivalents are used in the Italian interface):

> **Feedback.** "Please review my design against the mandatory rules. Does it comply? What stands out?"
> 
> **Ideas.** "Do you have 1-3 quick ideas to improve this design?"
> 
> **Inclusion.** "How inclusive does this design look? Any quick tips?"

**Note.** In the evaluated prototype the rule block named the rule categories but did not enumerate the individual rules. Formal constraint checking is performed by the separate rule-based engine and enforced at export, so the feedback instance does not verify compliance against the formal rule set: its check is a soft heuristic drawing on the card descriptions and the model’s own pedagogical knowledge.

## B. Model and parameters
The observations reported in the paper were produced with Gemini 2.5 Flash, chosen for low latency, low cost and ready availability for rapid prototyping rather than for maximal reasoning capability. Generation parameters were left at the API defaults (temperature = 1) and were not tuned; no fixed seed was used, so outputs are only partially reproducible. No retrieval or embedded literature is used. The prototype has since been updated to a newer Gemini model (3.5 Flash), which is the version used in the user study.

## C. Rule-based knowledge base
The knowledge base is implemented in Prolog and is queried by the game through an XML interface. The board is sent as the activity context, goals and content together with a sequence of weekly columns; each column holds a Technique slot and two activity blocks, each with a Task slot, a Team slot and two Technology slots, every slot referencing a card by identifier. The engine returns the inconsistent slots, the cards missing for completeness, and suggested valid cards for open slots; constraint checking relies on unification and resolution, and suggestions are produced by a forward search. Teachers never see Prolog: the response is rendered as plain-language messages, e.g. “This Task must be preceded by a prerequisite Task”, “You cannot specify the same Technology twice for the same Task”, or “Two one-week Tasks cannot share a week”.
