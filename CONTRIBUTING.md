# Contributing

*[Türkçe](tr/CONTRIBUTING.md)*

Hale is private and in development. These rules hold for everybody who has access, and will hold later as well.

## Reporting

A good report says what you did, what you expected and what happened. *Help* in Hale Center makes a text with the state of the computer; names,
serial numbers and addresses are taken out. Read it before you attach it. Security problems: [SECURITY.md](SECURITY.md).

## Where does it belong?

The [map of the repositories](README.md#repositories) shows which part does what. If a change touches an interface between parts, it begins with
[CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md), then comes the code.

## Rules for the code

* Own programs in Go or Rust. QML, shell and C only where Plasma, the build or the kernel need them.
* `make check` passes. A repair comes with a test that fails without it.
* Whatever can be seen has been looked at: in Turkish and English, by night and day, on small and large screens.
* Files stay below 500 lines. Input is checked where it comes in. No secrets, no telemetry.
* Hale is light: 4 GB of memory must be enough. What runs all the time has to earn its place.
* Nothing may require a terminal.

## Commits

In English, in the imperative, one subject per commit: "Keep the menu on the screen while Esc is held". The message says what changes for the
person or the system, not which files were touched.

## Words and looks

* Turkish and English are written separately, not translated word by word. Say what happens. An error says what did not happen, why, and what to do.
* No exclamation marks, no names of internal parts, no jokes. A button says what it does.
* Colours, sizes and times come from `tokens.json` in [brand](https://github.com/Hale-Linux/brand); the five visual rules are in its README.

## These documents

English at the root and in `docs/`, Turkish under `tr/` with the same file names. Whoever changes one changes the other. State only what is true today and
mark what is planned.

## Licence

What you contribute comes under the licences in [LICENSE.md](LICENSE.md). They are a proposal until Hale is public.
