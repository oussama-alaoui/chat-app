# Chat App (ChatCord)

A real-time chat application with rooms, built with **Node.js, Express and Socket.IO**.

Based on the `package.json` description: *"Realtime chat app with rooms"*. It also wires up the Socket.IO Redis adapter and `moment` for timestamps.

## Tech stack

- Node.js + Express 4
- Socket.IO 4 for real-time messaging
- Redis adapter (`@socket.io/redis-adapter`)
- Static front-end in `public/` (with `_html_css/` assets)

## Getting started

```bash
npm install
cp .env.example .env   # fill in your own values
npm start              # or: npm run dev  (nodemon)
```

Then open the app in your browser and join a chat room.

## Project structure

```
server.js   # Express + Socket.IO server entry point
public/     # client-side pages/assets
utils/      # helper utilities
```

## Environment variables

See `.env.example`. Never commit a real `.env` file.

## License

MIT — see [LICENSE](LICENSE).
