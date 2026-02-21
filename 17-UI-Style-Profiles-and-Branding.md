# UI Style Profiles and Branding

DomNexDomain includes a built-in style system so operators can keep a consistent visual language across the control plane and edge-facing pages.

## Available style profiles

- `Monolith`
  - clean, high-contrast default profile
- `CyberMonolith`
  - neon-accent variation with the same structural UX behavior
- `Custom`
  - JSON-based custom palette override

## Where style changes apply

A profile update affects:

- Dashboard
- MetricCenter
- LogCenter
- login overlays
- smart edge error pages

This ensures the UI and user-facing error surfaces remain visually aligned.

## Logo integration

DomNexDomain branding/logo is integrated into:

- left navigation panel
- login page overlay
- smart error pages

Goal:

- immediate product recognition for operators and end users
- consistent incident screenshots and support references

## Custom profile notes

When using `Custom`, keep colors readable:

- ensure text/background contrast is high enough
- avoid near-identical border/background values
- test Dashboard + LogCenter + error pages together after saving

## Operational recommendation

Treat style changes like configuration changes:

1. apply in Settings
2. verify admin pages
3. verify one smart error page path (for visual quality and readability)
4. keep one stable fallback profile ready (`Monolith`)
