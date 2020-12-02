### Duration
A game lasts at most 1 hour. If the level has not called [`stop_game`](https://github.com/jyaif/ppl-utils/wiki/API_pewpew_lib#void-stop_game) by then, it will be called automatically.
The reason for this limitation is that replays then become too large.

### Memory usage
The Lua interpreter can't use more than 2MB of memory. Unless you have a memory leak in your level, it shouldn't be a problem.