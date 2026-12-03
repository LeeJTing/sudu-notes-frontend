# SuDu Notes Frontend

Vue and Bootstrap provide a responsive editor with a searchable notes list and a confirmation dialog for deletion.

## Run locally

With the Spring Boot backend running on port 8080, use Node.js 22 and run these commands.

```sh
npm ci
npm run dev
```

Open [the Vite development server](http://localhost:5173). Set the `NOTES_API_TARGET` environment variable before running Vite if the backend is on a different origin. Vite proxies `/api` to it.

Run `npm run build` to produce the static files in `dist/`. The Dockerfile builds them and serves them through Nginx. Set `NOTES_API_UPSTREAM` to the API hostname and port at runtime. [Docker Compose and Railway setup](https://github.com/LeeJTing/sudu-notes-backend)

## Development Process

| Prompt | AI output | Changes or verification and why |
| --- | --- | --- |
| “CSS use **Bootstrap**” | A Bootstrap grid with a notes list and editor. | Used a stacked layout on narrow screens, kept form labels visible, and made each note a keyboard-focusable button. |
| “Delete a note with a confirmation prompt.” | A confirmation dialog. | Added the note title and focused Cancel when the dialog opens to reduce accidental deletions. |
