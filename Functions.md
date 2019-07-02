This is a list of functions implemented or planned in [insert language name].

| Token | Bytes | Pops | Effect |
| ----- | ----- | ---- | ------ |
| `plus` | unassigned | two integers | Pushes their sum. |
| `prime` | unassigned | one integer | Either asserts that it's prime and pushes it back, or pushes a boolean. I haven't thought this through. |
| `do` | unassigned | one list of functions | Pipes the current stack through the list. |
| `dup` | unassigned | one of anything | Pushes it twice. |
| `cut` | unassigned | nothing | Discards all previous choice points. (Just within the current list of functions?) |
| `ddump` | unassigned | nothing | Imperatively writes the whole stack to standard output, with every element using its internal representation. |