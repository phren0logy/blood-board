# Blood Board

A small task board for one person or a small team working with many agents.
The aim is to answer three questions quickly. Who has the task? What is
blocking it? Which revision actually landed?

**Under development.** This repository starts with the [first milestone](DESIGN.md).
It does not yet contain a working board.

## The intended workflow

Keep one private folder outside your source repositories. Run one Blood
executable against it. Open the generated board in a browser or read the
Markdown files directly. Give an agent one task and a distinct session ID.
The agent returns a patch or commit. The coordinator records what passed
and where it landed.

The first version needs no server, account, background process, external
database or AI provider. A single local coordinator owns writes. Never put
secrets, private conversations or customer data in a board you share.

[MIT license](LICENSE)
