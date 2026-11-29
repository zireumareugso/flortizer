# flortızer

A Claude skill that helps you talk to a woman. Send a screenshot of an Instagram DM, a story, a profile or a dating app match, and ask "what do I write?". The skill suggests 2-3 messages made for that person. It says what each message does and what the next move is. It also works for meeting someone in person.

The advice is based on research since 1945 in language studies, women's writing and feminist theory, psychology, sociology and biology. Version 3 screened about 280 academic records and uses about 70 works. The full list is in `skills/insta-flort-kocu/references/research-base.md`.

## What it does and does not do

It does:
- find a hook and a question to open the chat, made for her
- move compliments from looks to taste, ideas and work
- read her energy and her flirting style
- help you end a chat kindly instead of ghosting
- give a Teoman tone (honest, self-mocking, slow) or a Barney tone (confident, big humor)

It does not:
- use manipulation like negging, lies, fake identities or jealousy games
- keep going after a "no" or after silence
- write sexual messages or anything with unsolicited images
- write messages for someone who seems under 18, drunk or uncomfortable

## Install

**Claude Code:**

```
/plugin marketplace add zireumareugso/flortizer
/plugin install flortizer@flortizer
```

**claude.ai:** download `flortizer-skill.zip` from this repo and upload it in Settings > Capabilities > Skills.

## Example

> (story screenshot: a coffee cup and a Virginia Woolf book) what do i write to this

The skill might suggest: `mrs dalloway or a room of one's own` (send this first: it shows you noticed the book, and it is an easy question to answer).

## Languages

The instructions are in English. The skill writes messages in the language of the chat. For Turkish chats it uses casual spelling ("napıyosun", "bi").

## License

MIT
