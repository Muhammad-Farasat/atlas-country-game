# Atlas — country guessing game

Requires Node.js 18+. No dependencies or API keys.

Run `npm start` in this folder, then open http://localhost:3000. Solo mode and multiplayer both use the server. For friends on the same network, open the website using the host computer's LAN IP and port 3000 before creating the room. For remote friends, deploy to a public Node.js host (e.g. Railway or Render) and share the generated link from that public URL. Use one server instance; rooms are in memory and disappear on restart. A host can end a round if a player disconnects. No accounts, persistent scores, or anti-cheat protection are included.

10 random rounds, 100 points per correct guess. One attempt per round. Map data: Natural Earth low-resolution public-domain dataset; simplified boundaries omit some small countries and may reflect historical or disputed boundaries. Antarctica excluded. Country names are not displayed on the map; the map JSON is public, so this is a casual game, not cheat-proof.
