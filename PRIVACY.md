# Privacy

The NerveDeck Companion for JetBrains IDEs:

- **collects nothing and sends nothing.** It makes no network requests, has no analytics, no
  telemetry and no crash reporting.
- **listens only on your own computer** (`127.0.0.1`), so other devices on your network can't reach
  it, and it refuses requests from web pages.
- **answers only NerveDeck**, which asks it to run IDE actions and to list your run configurations so
  you can pick one on a button. That information goes no further than NerveDeck on the same computer.
- **stores only its own settings** (port, optional password, on/off) in the IDE's settings.

The password, if you set one, is stored in plain text in the IDE's settings and in NerveDeck's
plugin settings on the same computer. It stops other programs on your computer from using the
companion; it isn't meant to protect anything beyond that.

For NerveDeck itself see the [NerveDeck privacy policy](https://github.com/NerveDeck/nervedeck/blob/master/app/src/legal/privacy.md).
Questions: open an issue at https://github.com/NerveDeck/nervedeck-intellij-companion/issues.
