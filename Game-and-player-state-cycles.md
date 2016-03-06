
## Outline

    lobby


    playWeek

        survey -> report +-> drill -> wells
                         +------------^

        survey -> report +-> drill -> wells
                         +------------^

    weeklySummary

## Walkthrough

When the game is started it is put in the lobby state. From here, POSTs to
the game are joins.

    POST /game/0/ <bob>
    POST /game/0/ <joe>

And GETs on the game endpoint return the high-level status. Clients are
polling this every second.

    GET /game/0/ -> {players: {"bob", "joe"}, started: false}

Player 0 is designated the game owner. The game owner's first POST to the
game endpoint starts the game. (Typically the POST response body is the
view of the new state but in this case the client doesn't need it.)

    POST /game/0/player/0/ -> nil

(The overall game state has now moved from lobby to playWeek. Meanwhile
 each player has been assigned their own state function cycle for the week.
 Each player starts in the survey state which begins by blocking until a move
 is received.)

On the next poll of game status, all players including the owner would see
that the game has begun.

    GET /game/0/ -> {players: {"bob", "joe"}, started: true}
    GET /game/0/ -> {players: {"bob", "joe"}, started: true}

This stops the polling loop, and the clients now do a GET on their respective
player endpoints.

    GET /game/0/player/0/ -> <survey-view>
    GET /game/0/player/1/ -> <survey-view>

(This corresponds to Game.View() which sends a noop to the move channel and
returns the survey view. [This noop concept is important because it allows
client to GET the appropriate view for the current state without progressing
the gameplay i.e. page reloads work.])

Each individual gameplay move is made by POSTing to the player endpoint. The
request body is a JSON serialized integer which is generally the index of the
item that the player is operating on. In the survey state it is the index
of the site to survey. The report view for the surveyed site is returned.

    POST /game/0/player/0/ <site index> -> <report-view>
    POST /game/0/player/1/ <site index> -> <report-view>

(The player is advanced to the report state which returns the report view and
 then blocks waiting on a move.)

In the report state, the integer provided in the POST request body is the
index into the two available choices [no, yes].

    POST /game/0/player/0/ 1 (yes) -> <drill-view>
    POST /game/0/player/1/ 0 (no) -> <wells-view>

Now the player's states have diverged, with bob going to the drill state and
joe proceeding directly to the wells state.

In the drill state, there is no relevant index. The choices are either 'do it'
or quit. -1 is used as a quit signal here. The index is otherwise ignored. If
the player hits oil or dry holes, no quit signal is required.

    POST /game/0/player/0/ -> <drill-view>
    POST /game/0/player/0/ -> <drill-view>
    POST /game/0/player/0/ -> <drill-view>
    POST /game/0/player/0/ -> <drill-view>      *hits oil here*
    POST /game/0/player/0/ -> <wells-view>

(Upon entering the wells state, the wells view is returned and then it blocks
 waiting for a move.)

In the wells state, the POST request body integer is the index into the
player's wells list. Posting a well index is a request to sell that well. The
quit signal (-1) is used to signal completion of well sales.

    POST /game/0/player/0/ 0 (site 0) -> <wells-view>
    POST /game/0/player/0/ -1 (quit) -> <weeklySummary-view>
    POST /game/0/player/1/ -1 (quit) -> <weeklySummary-view>

(Each player's weekly state loop has now completed. And the game state has
 moved from playWeek to weeklySummary.)

Clients now poll the game endpoint which returns the updated player finances
when the players complete their turns.

    GET /game/0/ -> <weekly-summary-state>

When all players have completed their turns, a new week begins, the game enters
the playWeek state and the players once again enter the survey state. After
players confirm individually (client side) they're done looking at the weekly
summary, the client once again polls for survey state.

    GET /game/0/player/0 -> <survey-view>
