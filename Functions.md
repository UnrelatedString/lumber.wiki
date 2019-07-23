This is a list of functions implemented or planned in [insert language name].

| Token | Bytes | Pops | Effect |
| ----- | ----- | ---- | ------ |
| `plus` | unassigned | two integers | Pushes their sum. |
| `prime` | unassigned | one integer | Either asserts that it's prime and pushes it back, or pushes a boolean. I haven't thought this through. |
| `do` | unassigned | one list of functions | Pipes the current stack through the list. |
| `do_on` | unassigned | one list of functions, one list of values | Applies the functions to the given stack argument. |
| `dup` | unassigned | one of anything | Pushes it twice. |
| `cut` | unassigned | nothing | Discards all previous choice points. (Just within the current list of functions?) |
| `sdump` | unassigned | nothing | Imperatively writes the internal representation of the current accessible program state to standard output. |
| `magic` | unassigned | the entire stack | Permutes the entire stack, creating a choice point. (I'm not entirely sure how useful this will be, both because a lot of builtins will probably end up being able to permute their arguments anyhow, and because a lot of times most of the values on the stack will all be the same type. Makes me wonder if maybe I want to have a large selection of specific types, to minimize how much manual stack management is needed--perhaps if the specific typing works out well enough, it could be useful to make `magic` always preserve the relative order of values of the same type.) |