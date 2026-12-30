# Projects developed for Impacto Relâmpago

[Back to my profile](README.en.md) · [Português](casos.md)

<a name="atlas"></a>

## Atlas Gestão Ótica

![Glasses, a work order and a calendar representing order tracking.](assets/atlas-otica.png)

**Are my glasses ready?** · *On hold*

Someone orders a pair of glasses and messages the store a few days later to ask whether they’re ready. If the glasses are still at the lab, the customer has to ask again later. The store already records each stage on the work order. How could customers check that information themselves?

**Each order has its own link.** Staff copy it from the work order and send it to the customer. The portal shows the stage recorded by the store. The glasses might be at the lab or being assembled. Once the store marks them as ready for pickup, the customer knows it’s time to come in. The same link works for each visit to the portal.

I built and maintained Atlas. I also noticed staff filling in a paper work order and then typing the same details into a computer. In Atlas, they can photograph the prescription and check the fields the system fills in from the image.

The store also has a module for managing tax invoices.

---

<a name="oraculo-crm"></a>

## Oráculo CRM

![A message, a phone call and an appointment on a calendar.](assets/oraculo-voz.png)

**From a WhatsApp message to a booking** · *In production*

The agency generated inquiries for optical stores. Some people messaged a store on WhatsApp and waited for a reply. The conversation could end before anyone checked the calendar.

**“Do you have any openings tomorrow afternoon?”** To answer, the AI needs to know which slots are open. Oráculo checks the CRM calendar and can book an appointment once the customer picks a time. This works even when no one is watching the phone. Staff can then follow the inquiry through the pipeline and record whether the person attended.

**A phone call has a different rhythm.** In a chat, people can scroll back to the first question. On the phone, they have to remember every question until they get a chance to reply. That’s why the voice interaction uses short sentences, asks one question at a time and pauses to let the caller finish.

I worked on n8n workflows and integrations. I adjusted the AI voice’s pacing and intonation to make questions easier to follow and give callers room to respond.

---

<a name="apolo-ops"></a>

## Apolo Ops

![A spreadsheet connected to a client folder and an advertising campaign.](assets/apolo-agencia.png)

**The spreadsheet that inspired Apolo** · *Internal platform*

When I joined a marketing agency, the team kept company records and client notes in a spreadsheet. Anyone working on an account needed a way to catch up on what the agency and the client had discussed.

I built the first version of Apolo Ops to automate that routine and organize information by client. Today, this internal platform brings together client records, financial management and tools for creating and managing Meta Ads campaigns.

**What if a campaign is starting very few conversations?** The team can check the goal agreed on in a meeting, compare how much each ad cost and how many conversations it generated, and open a preview of each ad. That helps the team judge whether the message makes the offer clear before deciding to change the budget.

---

<a name="galact-studio"></a>

## Galact Studio

![A selected frame and an audio track in the video editing timeline.](assets/galact-video.png)

**Editing video through chat** · *In development*

Watching a rough cut, you might know the intro runs too long and needs a title. To make the change, you still have to find the right place to cut and position the title on the timeline.

**“Shorten the intro and add a title.”** In Galact Studio, an editor can send that request to an AI assistant connected to the editing tools. Tests showed how to check the result in the preview and on the timeline. If the title appears too early, for instance, the editor can ask for another change in chat and review the result before exporting.

In a separate test, a transcript helped identify excerpts and suggest vertical clips. Editors could check the selection, framing and captions before deciding what to use.

Galact Studio is in development. My contribution is limited to maintenance and small improvements.

## Contact

[dev.gabrieldealmeida@gmail.com](mailto:dev.gabrieldealmeida@gmail.com) · [LinkedIn](https://www.linkedin.com/in/gabriel-de-almeida-castro-b5078b459/) · [GitHub](https://github.com/xArycBR)