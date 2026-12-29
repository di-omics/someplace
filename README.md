# someplace

A voice companion inside a generated world.

Built for Hack with VoiceOS (Frontier Tower, San Francisco, Sunday Aug 9 2026).

Status: a concept page written on Aug 8 2026, the day before the hackathon. The
plan in [PLAN.md](PLAN.md) is from that day: its prices and vendor dates were
checked on Aug 8 2026 and are not kept up to date. The companion itself is not
in this repo.

Say where you want to be. 60 seconds later you are there: walking, talking,
clearing your head with someone who remembers you. Not a chatbot with a face.
A place you go. For anyone from kids to grandparents.

## The one-line architecture

Every turn, the companion returns 2 things: what it says, and what the scene
should be, as `{ location, mood, time_of_day }`. The frontend just renders
state. That one contract is the whole demo.

## Layers

- Voice: VoiceOS, real-time conversation
- Brain: one agent returns the spoken reply plus a scene directive
- Scenes: pre-generated stills in one locked style first; live generation as
  stretch, with the latency hidden inside the companion narrating the walk
- Memory: persists across visits and opens the next conversation

## The page

`index.html` is the 1-page concept, including an interactive scene where the
world responds to the mood you pick. No build step, no dependencies: open it
in a browser.
