# Dashboard Widget Guide

DomNexDomain now uses a per-user, tab-based dashboard system.

Each user can build their own operational view without changing dashboards for other users.

## What You Get

- Multiple dashboard tabs per user
- Editable widget grid (add/remove/reorder/resize)
- Built-in system presets
- Per-user saved layout

## System Presets (Default)

New users start with these tabs:

- `Minimal`
- `Security`
- `Network`
- `Forensic`

These presets are not locked.  
You can rename, edit, delete, or replace them.

## Edit Mode

Open `Dashboard` and click `Edit Dashboard` (top action bar).

While edit mode is active:

- `Edit Dashboard` becomes `Save Dashboard`
- You can add tabs
- You can rename/delete the active tab
- You can add widgets from the Widget Store
- You can remove widgets from the current tab
- You can reorder widgets (up/down)
- You can change widget block size (`S`, `M`, `M Tall`, `L`, `XL`)

Click `Save Dashboard` to persist your layout for your current user account.

## Widget Store

Widget Store groups widgets by category:

- `Metrics`
- `Traffic`
- `Security`
- `Operations`
- `Quick Actions`

Each widget entry contains:

- Friendly title
- Short description
- Add action

## Grid Behavior

- Desktop uses a 12-column grid
- Widgets are block-sized and snap into the grid
- Mobile collapses to a single-column layout for readability

## Per-User Scope

- Dashboard layouts are user profile data
- Changing your layout does not affect other users
- Read-only users can still keep their own dashboard preferences

## Quick Tips

1. Start from `Security` if you operate internet-facing services.
2. Use `Forensic` as your investigation view during incidents.
3. Keep `Minimal` for daily checks.
4. Add `Quick Actions` only to tabs where fast operations are needed.
