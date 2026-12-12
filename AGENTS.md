# MinkaShot

Scoped notes for `MinkaShot/`. The root `AGENTS.md` applies here as well, and says how these files
are organised.

Screenshot tool. Print arms its daemon: frozen frame + loupe crosshair → region/window capture
to `~/Pictures/Screenshots/`. The command line is `minkashot full|region|win|list` (`minka
minkashot ...`): no overlay, no input, an exit status for each failure. `win` captures a window's
own buffer through the toolkit's ext-image-copy-capture (occlusion-free, no raising). MinkaCap,
its own crate until 25/11/2026, became `win` and `list`; the `MinkaCap` name went with the QML
daemon that called it (26/11/2026). `minkashot daemon` is the daemon, one per session: it holds
`$XDG_RUNTIME_DIR/minkashot.lock`, hears Print and answers `minkashot interactive|cancel|status`
(exit 5 when none runs). It has the whole overlay: each output frozen under its own layer, drag,
loupe, window pick, the compact md3e toolbar (delay, Window, retry, copy to the clipboard as
`image/png`), the countdown, and a snackbar when a save or copy fails. The session config starts
it through `/usr/lib/minka/minka-keep` (log `~/.local/state/minka/minkashot.log`, restarted like
the shell). The QML tree was deleted on 26/11/2026. Packages up to minkade 0.96.0-1 install it
(`/usr/share/minka/MinkaShot`) and a `/usr/bin/MinkaCap` link, and 0.96.0 starts neither.

Anything drawn follows `docs/agents/ui.md` (Proustite colours, Material 3 Expressive widgets,
density), and the toolkit's own notes are in `docs/agents/antiwebui.md`: read both before changing
what a window shows.
