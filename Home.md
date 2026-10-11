# Festive Effects

Adds a lighthearted festival of effects for students on the Moodle platform. Navigation links that dodge
the cursor, an animated support mascot, text fields that shrink as you type, a
random layout prank and a cursor glow trail - all controlled from a single
settings page. Staff and administrators are never affected, and every user can
turn the effects off for their own account.

## Requirements

- Moodle 5.1 or later (Moodle LMS and Moodle Workplace).
- No extra PHP extensions beyond the Moodle standard set.
- No third-party libraries, no Composer.

## Installation

1. Copy the `festivemoodle` folder into `local/` of your Moodle installation, so
   the plugin is at `local/festivemoodle`.
2. Log in as an administrator and visit
   **Site administration -> Notifications** to install it.
3. The plugin is **disabled by default**. Enable it under
   **Site administration -> Plugins -> Local plugins -> Festive Effects**.

## Who sees the effects

Effects are only ever applied to users holding the **Student** role. Anyone with
a staff-level role (teacher, non-editing teacher, manager, course creator) is
never affected - including accounts that also hold a student role. Site
administrators are never affected.

## Features

- **Run away navigation** - navbar, tab and breadcrumb links dodge away from the
  cursor a few times, then burst into themed confetti. Submit and other action
  buttons are never affected, so course work is never at risk.
- **Support mascot** - an animated character floats in a corner holding a banner
  with a configurable message. It follows the explosion theme (a cat by default,
  a Halloween pumpkin or a Christmas Santa). Clicking it turns all effects off
  for that account.
- **Shrinking inputs** - text inputs and textareas shrink as you type and grow
  back as you delete.
- **Typing prank** - rainbow-coloured characters or random emoji while typing.
  Password fields are always left untouched.
- **Prank layout** - a small random layout change on page load that reverts to
  normal after a set number of pranked loads.
- **Cursor glow trail** - a themed glowing trail follows the pointer and fades.

## Settings

All settings live under
**Site administration -> Plugins -> Local plugins -> Festive Effects**. Feature
settings appear automatically when the master switch is on.

| Setting | Purpose | Default |
| --- | --- | --- |
| Enable Festive Effects | Master switch for all effects | Off |
| Enable runaway navigation | Links that dodge the cursor | Off |
| Catch limit | How many times a link dodges before settling | 3 |
| Animation speed | Slow / Medium / Fast | Medium |
| Explosion theme | Confetti / Halloween / Christmas | Default (confetti) |
| Enable prank layout | Random layout change on load | Off |
| Number of pranked loads | Loads before the page returns to normal | 3 |
| Enable shrinking inputs | Shrink text fields while typing | Off |
| Shrink intensity | Mild (1.5x) / Medium (2x) / Wild (3x) | Medium (2x) |
| Typing effect | Off / Rainbow / Emoji | Off |
| Emoji character limit | Characters shown as emoji before real text | 5 |
| Mascot banner text | Message held by the mascot | "No more jokes" |
| Enable cursor glow trail | Glowing trail following the pointer | Off |
| Glow trail length | Short / Medium / Long | Medium |
| Reset all user opt-outs | Re-enable effects for everyone who hid them | - |

## Turning the effects off

Every user who sees the effects can switch them off for their own account by
clicking the mascot. This removes the effects from the current page **without a
reload**, so no unsaved form data is lost.

Administrators can re-enable the effects for everyone from the settings page
using **Reset all user opt-outs**.

## Accessibility

- Every effect that involves movement honours the browser's
  **`prefers-reduced-motion`** setting: links stay still, no confetti or glow
  trail is rendered, and shrinking inputs and layout pranks do not run.
- No keyboard shortcut, focus order or form value is changed.
- Password fields and read-only inputs are never touched.
- Decorative elements (typing mirrors, confetti, the cursor glow) are hidden
  from assistive technology.
- The rainbow typing palette keeps at least a **4.5:1** contrast ratio against
  its background.
- Each effect can be switched off independently, and any user can opt out
  entirely for their own account.

## Privacy

The plugin stores one per-user preference (`local_festivemoodle_disabled`)
recording whether a user has turned the effects off. It is declared through the
Moodle Privacy API and removed when the plugin is uninstalled.

The browser also keeps a small counter in local storage recording how many page
loads received the layout prank (per installation). It contains no personal data
and is cleared with the browser's site data.

## Support

Report bugs and request features through the public issue tracker:
<https://github.com/alvesker86/moodle-local_festivemoodle-issues/issues>

## License

GNU General Public License v3 or later. The plugin is sold through Moodle
Marketplace; a purchase provides download access, updates and support. As GPL
code, once obtained it may be used, modified and redistributed under the GPL's
terms.

## Trademarks

Moodle is a registered trademark of Moodle Pty Ltd. Festive Effects is an
independent plugin and is not affiliated with or endorsed by Moodle Pty Ltd.