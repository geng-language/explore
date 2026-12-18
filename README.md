# explore

`Geng.Explore` runs a state machine through every order its steps can come
in, breadth first, for a test. If a step breaks a rule, the test fails with
the shortest list of steps that gets there. If none does, it says how many
states there were.

This is what a model checker such as TLA+'s TLC does. The difference is that
the steps are your program's real Geng functions, not a separate model of
them, and the search runs inside `geng test`. It is pure Geng with no
platform code, so it runs on every target your tests do.

## Adding it

Add it to the `geng.toml` of the project that holds your tests:

```toml
[dependencies]
"github.com/geng-language/explore" = "0.1.0 <= v < 0.2.0"
```

## Using it

You describe the program as a machine:
- a node, which is a state;
- the choices open at a node;
- a step that takes a choice.

What the choices are is up to you: a user's actions, the order two
processes' messages arrive in, a lost message, a process killed. Each step
checks the rules and says what broke:

```geng
found =
    Explore.breadthFirst
        { limit = 5000
        , split = \n -> { kept = n, copy = n }
        , open = \n -> choicesAt n
        , step = \c n -> stepped c n
        , key = \n -> keyOf n
        , ended = \n -> Array.isEmpty (choicesAt n)
        , steps = \n -> n.steps
        }
        (start {})

found.broken == Nothing
```

The `key` decides when two nodes are the same state, so it should hold
everything that decides what can happen next, and nothing else.

`Explore.eventually` checks the other kind of property: that something good
always happens, such as a lock released or a process exiting. You say what
is owed at each node and how fair each choice is. A run fails when the steps
can end, or go round a fair cycle for ever, with something still owed.

[Testing every order](https://geng-lang.org/docs/explore/) on geng-lang.org
is the guide. It works through an example, explains each of the machine's
fields and how to choose the key, and covers `eventually` and states that
hold builders. `geng doc Geng.Explore` shows the module's documentation.

## Its tests

```sh
cd tests
geng test
```

In the Geng repository, the `suites` gate runs them on Node.js, natively and
on the BEAM.

## License

BSD-3-Clause; see [LICENSE](LICENSE).
