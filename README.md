# smart-voice-replies

A mobile UX prototype exploring structured, low-friction ways to triage, scan, and reply to incoming voice notes inside a WhatsApp group chat experience.

- **Live prototype:** https://wapp.hovavnuriel.com
- **Case study:** https://www.hovavnuriel.com/thoughts/reply-smarter-to-whatsapp-voice-notes

![Smart Voice Replies Prototype Preview](docs/preview.gif)

## Key UX & prototype notes

- **Voice-note friction:** voice notes in busy group chats are slow to scan, hard to reference, and awkward to answer. You have to listen before you know whether a note matters.
- **Structured triage & replies:** the prototype explores ways to see what a voice note is about and reply to the relevant moment, rather than replying to the whole message.
- **v1.8 prototype chrome:** a version badge sits at the bottom-left. A bottom-right pill links to the author, the article, and LinkedIn.

## Project structure

```
src/      React + TypeScript app (components, data, types, utils)
public/   Static assets
docs/     Documentation assets
```

Built with React 19, Vite, Tailwind CSS, and TypeScript.

## Local development

```bash
npm install
npm run dev      # start the dev server
npm run build    # type-check and build to dist/
npm run preview  # preview the production build
```

---

Designed and built by [Hovav Nuriel](https://www.hovavnuriel.com), Head of Product Design · [Case study](https://www.hovavnuriel.com/thoughts/reply-smarter-to-whatsapp-voice-notes) · [LinkedIn](https://www.linkedin.com/in/hovav/)
