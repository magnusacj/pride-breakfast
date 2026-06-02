# Pride Breakfast Quiz

A mobile-first Node/Express quiz website for a workplace Pride breakfast. It is designed for a small in-person group, around 25 participants, with no login and no database.

## Features

- 12 multiple-choice Pride/LGBTQ+ inclusion questions
- One question at a time
- Immediate feedback with a short explanation
- Local score per person/device
- Nickname input stored locally in the browser
- Final score screen
- Copy my score button
- Accessible colours, visible focus states and large tap targets
- Warm, inclusive and professional tone
- Railway-ready using `process.env.PORT`

## Project structure

```text
.
├── package.json
├── server.js
├── public
│   └── index.html
└── README.md
```

## Run locally

```bash
npm install
npm start
```

Open `http://localhost:3000` in your browser.

## Deploy on Railway

1. Create a new Railway project.
2. Connect this repository or upload the project files.
3. Railway should detect Node.js automatically.
4. Use the default start command:

```bash
npm start
```

The app reads the port from `process.env.PORT`, which Railway provides automatically.

## Notes

This app does not collect responses, store participant data on a server or use a database. Each participant's progress and score exist only in their current browser session, with the nickname optionally remembered in `localStorage` on that device.

The questions are intended for general workplace learning and discussion, not as legal, HR or policy advice. Adapt wording to your organisation's context and policies where needed.
