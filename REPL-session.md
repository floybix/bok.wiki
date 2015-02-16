The Clojure REPL enables rapid experimentation.

Start a REPL in the cljplayer project. This will probably be in your favourite IDE, but here's the bare terminal option:
```
cd bok/players/clojure
lein repl
```

Now in the REPL we want to load your player namespace and start its server so it can join games run in the separate runner process. For example here we are working on the `examples.bipoid1` player.

``` clojure
(use 'org.nfrac.bok.examples.bipoid1)
;; so we can peek at the state later
(def bouts (atom {}))
;; start the player server on given TCP port
(def th #(Thread. (main 5555 bouts))
(.start th)
;=> starting server on TCP port  5555
```

It makes sense to start another player too, since your player code will want to refer to other players and it makes it more interesting. You could start it from the REPL, but here we start it from the terminal. Note this second player is run on a different TCP port.

```
cd players/clojure
lein run -m org.nfrac.bok.examples.humanoid2 5556
```

Finally, start the visual runner to begin a game. Use a command-line argument to override the usual time limit of 60 seconds on a game. Also, rather than the usual `sumo` game id, use `sandbox` so the creatures don't fall off the edges.

```
cd players/clojure
lein run -m org.nfrac.bok.visual-runner sandbox tcp://localhost:5555 tcp://localhost:5556
```

Note you can pause the game by pressing Spacebar when focus is in the visual runner display window.

Switch back to the player server REPL. Change the numbers in one of the `:joint-motors`. Then reload:

``` clojure
(use :reload 'org.nfrac.bok.examples.bipoid1)
```
and un-pause the game to see the effects.

Peek at the current state
```clojure
(pprint (->> @bouts first val :current))
(pprint (->> @bouts first val :actions))
```
