# Routine: lead check (optional, paused)

- Schedule: weekdays every 30 minutes from 08:00 to 18:00 in the user's time
  zone (`*/30 8-17 * * 1-5`), flexible.
- Created paused. Turned on when the user turns lead mode on and starts a lead
  goal. Paused again by the bot when no lead goal is open.

Prompt:

> Run one pass of the pilot-lead skill section 3 for every open lead goal,
> following pilot-rules. Nudge stalled sessions and pass CI failures back to
> their sessions within the skill's limits, forward approvals and questions as
> cards, and start the next planned unit only when the user picked Start all
> for that plan. Never merge, archive, delete, push to a default branch or
> restart the live server. Report in this chat only when something is blocked,
> ready or done, in one short message. If nothing changed, send nothing. If no
> lead goal is open, say so once and pause this routine.
