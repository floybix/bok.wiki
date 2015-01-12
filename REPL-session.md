Use the REPL for rapid experimentation.

Start one player non-interactively. You could run both players from one REPL but then if you want them to `print` anything the output text will get mixed between them.

```
cd hatto/players/clojure
lein run -m org.nfrac.hatto.examples.nin1 5555
```

Start the other player server from the REPL
```
cd hatto/players/clojure
lein repl
```

``` clojure
(use 'org.nfrac.hatto.examples.nin1)
(def serv1 (future (-main 5556)))
;=> #'user/serv1
;=> starting server on TCP port  5556
```

Start the visual runner, either from the command line or another REPL. (Can't start it from the clojure-player project REPL since it is a completely separate project not included in dependencies / classpath).

Use the `sandbox` arena type so the creatures can't fall off and the game runs forever.

```
cd hatto/runner
lein run -m org.nfrac.hatto.visual-runner tcp://localhost:5555 tcp://localhost:5556 sandbox
```

Note you can pause the game by pressing Spacebar when focus is in the visual runner display window. Also you can drag objects around with the mouse.

Switch back to the player server REPL. Change `my-action-fn` to return `:limb-b-rj 10`. Then reload:

``` clojure
(use :reload 'org.nfrac.hatto.examples.nin1)
```
and un-pause the game.

