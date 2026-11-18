# someplace

A voice companion inside a generated world.

Built for Hack with VoiceOS (Frontier Tower, San Francisco, Sunday Aug 9 2026).

Status: concept and pitch page, written the day before the hackathon. The build plan is
in [PLAN.md](PLAN.md). The companion itself is not in this repo.

Say where you want to be. Sixty seconds later you are there: walking, talking,
clearing your head with someone who remembers you. Not a chatbot with a face.
A place you go. For anyone from kids to grandparents.

## The one-line architecture

Every turn, the companion returns two things: what it says, and what the scene
should be, as `{ location, mood, time_of_day }`. The frontend just renders
state. That one contract is the whole demo.

## Layers

- Voice: VoiceOS, real-time conversation
- Brain: one agent returns the spoken reply plus a scene directive
- Scenes: pre-generated stills in one locked style first; live generation as
  stretch, with the latency hidden inside the companion narrating the walk
- Memory: persists across visits and opens the next conversation

## Pitch page

`index.html` is the one-page pitch, including an interactive scene where the
world responds to the mood you pick. No build step, no dependencies: open it
in a browser.
