# Sonic Frameworks Windowsystem Release Notes

The SonicDE component that lets apps and the desktop find out about, arrange and interact with the windows on your screen.

## Unreleased

- Applications that also support Wayland, such as Tremotesf, can be built for SonicDE again. They're never told they're running on Wayland.
- Programs that run without a visible display, such as background tools, now get safe answers instead of crashing when they ask about windows.

## 6.31.0.1 (2026-10-23)

- Programs that run without a visible display, such as background tools, now get safe answers instead of crashing when they ask about windows.

## 6.31.0 (2026-10-20)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.30.0 (2026-09-12)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.29.0 (2026-08-07)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.28.0.1 (2026-07-17)

- Improved stability: a window-sharing request that isn't available on SonicDE's X11 desktop now returns safely instead of risking a crash.

## 6.28.0 (2026-07-14)

- Window information stays correct after the display server restarts, avoiding mix-ups with window titles, states and types.
- Behind the scenes: developer tooling and code formatting updates.

## 6.27.0 (2026-06-05)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.26.0 (2026-05-01)

- Behind the scenes: removed an obsolete build setting.

## 6.25.0 (2026-04-03)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.24.0.1 (2026-03-18)

- Streamlined for SonicDE's X11 desktop: Wayland-only code has been removed, making the package leaner and simpler.
- Behind the scenes: documentation update.

## 6.24.0 (2026-03-18)

- Behind the scenes: modernised keyboard key lookups, developer tooling support and documentation updates.

## 6.23.0 (2025-12-16)

- Behind the scenes: documentation update.
