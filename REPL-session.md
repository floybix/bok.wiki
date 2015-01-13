Use the Clojure REPL for rapid experimentation.

Start a REPL in the cljplayer project. This will probably be in your favourite IDE, but here's the bare terminal option:
```
cd hatto/players/clojure
lein repl
```

``` clojure
(use 'org.nfrac.hatto.examples.legge1)
;; to peek at the state later
(defonce bouts-a (atom {}))
(defonce bouts-b (atom {}))
;; start up 2 player servers
(future (main 5555 bouts-a))
;=> starting server on TCP port  5555
(future (main 5556 bouts-b))
;=> starting server on TCP port  5556
```

Start the visual runner, either from the command line or another REPL. (We can't start it from the cljplayer project REPL since it is a completely separate project not included in dependencies / classpath).

Use the `sandbox` arena type so the creatures can't fall off and the game runs forever.

```
cd hatto/runner
lein run -m org.nfrac.hatto.visual-runner tcp://localhost:5555 tcp://localhost:5556 sandbox
```

Note you can pause the game by pressing Spacebar when focus is in the visual runner display window. Also you can drag objects around with the mouse.

Switch back to the player server REPL. Change `my-action-fn` to return `:limb-a1-rj 10`. Then reload:

``` clojure
(use :reload 'org.nfrac.hatto.examples.legge1)
```
and un-pause the game.

Peek at the current state
```clojure
(pprint (:current (val (first @bouts-a))))
```

