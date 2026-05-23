# Feature: Websockets

## Commit: Basic websocket implementation (Maj Donko)

### server.js
- Namen: Omogoči WebSocket povezavo na backend in jo zaščiti z access tokenom.
- Način: Uporabi `WebSocketServer({ noServer: true })` in `server.on('upgrade')`, kjer:
  - dovoli upgrade samo za path `/live`
  - zahteva query parameter `token`
  - token preveri z `verifyAccessToken(token)` in rezultat zapiše v `request.user`
  - v primeru napake upgrade zavrne z JSON (`NO_TOKEN`, `TOKEN_EXPIRED`, `TOKEN_INVALID`, ...)

To pomeni, da websocket endpoint ni “public”, ampak je dostopen samo prijavljenim uporabnikom.

### sockets/wsHandlers.js
- Namen: Osnovni protokol za komunikacijo prek websocketov.
- Način:
  - `sendJson(socket, payload)` pošlje JSON samo, če je socket v `OPEN` stanju
  - `handleMessage(...)` parsira JSON message, podpira `ping -> pong`
  - za neznane `type` vrne error `UNKNOWN_MESSAGE_TYPE`

---

## Commit: SCRUM-63 Basic websocket implementation (Maj Donko)

### server.js
- Namen: Stabilizira websocket "upgrade" flow in doda bolj eksplicitno zavračanje requestov.
- Način: Doda helper `sendUpgradeRejection(socket, statusCode, statusMessage, errorCode)`, ki vrne HTTP odgovor in prekine povezavo (npr. ob napačnem URL-ju ali tokenu).

To pomeni, da frontend dobi takojšen razlog zakaj povezava ni uspela (in ne “silent fail”).

### sockets/wsHandlers.js
- Namen: Robustnejši parsing message-ov.
- Način:
  - invalid JSON -> `type: 'error', error: 'INVALID_JSON'`
  - `ping` -> `pong` + timestamp

---

## Commit: SCRUM-63 Full websocket implementation with placeholders for future functions (Maj Donko)

### sockets/wsHandlers.js
- Namen: Uvede “session management” (1 user = 1 aktivna websocket seja) in pripravi message tipe za nadaljnje funkcionalnosti.
- Način:
  - `activeSessions` (Map) hrani aktivne seje po `userId`
  - ob novi povezavi za istega userja zapre prejšnji socket (`Replaced by a new session`)
  - `handleMessage` uporablja `switch(message.type)` in doda placeholder “ack” odgovore za:
    - `subscribe_city`
    - `start_trip`
    - `stop_trip`
    - `location_update`
  - ob `socket.close` pobriše session iz `activeSessions`

To pomeni:
- uporabnik ne more imeti več vzporednih websocket povezav (prepreči podvajanje eventov / race conditions)
- backend že definira osnovni “protocol”, na katerega se lahko naveže MapView/live funkcionalnost
