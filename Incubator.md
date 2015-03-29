## Incubator

This is where some ideas are stored on possible future modules in Gears so I could give it some thought. If I like the idea enough here I might be able to commit to it fully enough to the point where I make a real issue for it or actually completely make it.

The table below contains the name of the module, the description, and a status on said idea. The statuses are as follows:

- **Pending**: Idea is pending. Completely neutral.
- **Plausible**: Idea seems plausible and might be worked on.
- **Unlikely**: Idea seems unlikely after some thought and won't be worked on.
- **Rejected**: Idea will not exist.
- **Demo**: Idea has a demo or proof of concept already that is worth expanding upon.
- **Accepted**: Idea was accepted and it's put in the main library.

If these were ranked from worst to best then it would be as follows:

>Accepted > Demo > Plausible > Pending > Unlikely > Rejected

Note that nothing is permanent. Something that was originally rejected could be brought back to life somehow and something accepted could be ultimately removed as well.

### New Modules

| Module    | Description | Status |
|:----------|:------------|:-------|
| Operators | Something similar to Boost.Operators except in modern C++. | Unlikely |
| System    | Cross platform system utilities such as multiple processes | Pending |
| Sockets   | Wrapper around sockets similar to those found in python    | Demo    |
| Signals   | Something similar to Boost.Signals2 but less complicated   | Demo    |
| Filesystem | Implementing the Filesystem TS for C++14.                 | Pending |
| Containers | Implement certain containers.                             | Demo    |
| Iterators  | Something similar to itertools                            | Rejected |

### Extensions to Old Modules

| Module | Extension | Description | Status
|:-------|:----------|:------------|:-------:
| Math   | rational  | A rational number class that is `constexpr` | Demo
| Math   | decimal   | An infinite precision base10 decimal class  | Pending
