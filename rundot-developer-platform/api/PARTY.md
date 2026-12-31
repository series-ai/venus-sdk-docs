# Party API (BETA)

A RUN party is a group of up to 6 players who stay together across games and
matches. RUN owns the party, its chat and its voice. Any member can suggest a
game. Each other member gets a card and taps Join.

- **A single-player game needs no code.** Each member who joins plays an own copy.
- **A multiplayer game can put the whole party in one private room, match after
  match.** It needs one config key and two calls.

{% hint style="warning" %}
All SDK methods can reject, and unhandled rejections crash the app. Always wrap SDK calls in `try/catch` or attach a `.catch()` handler. See [Error Handling](../error-handling.md) for details.
{% endhint %}

---

## 1. Mark the room type

Add `party` to one room type in `rundot/rooms.config.json`:

```json
{
  "rooms": [
    {
      "type": "arena",
      "file": "src/rooms/ArenaRoom.ts",
      "config": { "maxPlayers": 8 },
      "party": { "ready": true }
    }
  ]
}
```

RUN reads the seats from `config.playerCount` and `config.maxPlayers`. When both
are there, the smaller number counts. The room needs at least 2 seats. Only one
room type can have `party`. When the party is larger than the room, the first
members who join get the seats, and the others get a place in the next match.

Without this key, each member who joins opens an own copy of your game.

## 2. Take the rooms, and ask for the next one

```ts
import RundotGameAPI from '@series-inc/rundot-game-sdk/api'

// One time, after loading.
RundotGameAPI.party.onRoom((room) => startMatch(room))

// Behind Play and Play again.
async function play(): Promise<void> {
  try {
    if (await RundotGameAPI.party.requestRoom()) return
    startMatch(await RundotGameAPI.realtime.joinOrCreateRoom('arena'))
  } catch (error) {
    RundotGameAPI.error('Could not start a match', error)
    showMenu()
  }
}
```

### `onRoom(handler, options?)`

RUN gives your game each room of the party here: the first match, each next
match, and a match that already runs when a member arrives late.

- Call it one time, after loading, before you show your menu. RUN shows a loading
  screen over your game until the first room is there.
- `startMatch` must work more than one time without a reload. A game with a Play
  again button does this already.
- One member creates the room, and the others join it. The room is private. If the
  member who creates it fails, is slow or leaves, RUN asks another member.
- RUN leaves the room of the last match before it gives you the next one.
- `options.createOptions` go to your room when this player creates it. Do not set
  `createOptions.maxPlayers` below the seats in your config, because then some
  members get no seat.
- The call returns a `Subscription`. Your game can have one handler at a time.

The handler gets the room and a `PartyMatch`:

| Field | Meaning |
|---|---|
| `roomType` | The room type with `party` in your config |
| `partySize` | How many party members enter this match together. Use it to decide when the match can start. A member can still leave, so also start after a time limit |
| `matchNumber` | 1 for the first match of the party in your game, then 2, 3 and so on |

### `requestRoom()`

Call it when the player taps Play or Play again.

| Answer | Meaning | What to do |
|---|---|---|
| `true` | Party members are in your game. `onRoom` gets the room | Start nothing. Show that the player is ready |
| `false` | No party member is here, or the app is too old for parties | Play as usual |

The next match starts when all party members in your game are ready, or after 10
seconds with those who are. RUN shows the wait and the countdown over your game.
If the room fails, RUN shows Try again. Your game does nothing for that.

### Late members

Lock your room when a match cannot take more players. A late member then gets
“You are in the next match” and stays in party voice. When the room is not locked
and has an open seat, the member enters the match that runs.

You do not report the end of a match. The SDK sees when the player leaves the room
or the room closes, and `requestRoom` asks for the next match.

## Syncplay and other room layers

A game that creates its rooms with other functions gives `onRoom` those functions.
Use the `realtime` that you receive, because it makes the room private:

```ts
RundotGameAPI.party.onRoom((session) => startMatch(session), {
  create: (realtime) => createSyncplayRoom(realtime, roomOptions),
  join: (realtime, roomCode) => joinSyncplayRoomByCode(realtime, roomCode),
  leave: (session) => session.close(),
  onEnd: (session, ended) => session.onMatchEnd(ended),
})
```

- `leave` closes a room that the party does not use, and the room of the last match.
  It can run for a room that your game already closed.
- `onEnd` is optional. Call `ended` when the match is over. RUN then moves a player
  who chose to go to another game after this match.

## Guests

A guest can join the room of the party without a sign-in. A guest creates the room
only when your game lets guests play multiplayer.

## Privacy

Your game never learns who is in the party, and it gets no party ID, chat or voice.
While a player is in party voice, a clip cannot use the microphone or the camera.
`startRecordingAsync()` then throws `CAPTURE_CONSENT_DENIED`. Record again
with the microphone and the camera off: `{ audio: { microphone: false }, camera: false }`. When the player joins voice during a recording,
the recording continues without the microphone. See [Clips API](CLIPS.md).
