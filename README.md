
# Leads2Elevate — GoHighLevel Whitelabel CSS

A lightweight and maintainable CSS customization for the Leads2Elevate CRM, built on GoHighLevel (GHL).

The project focuses on brand consistency while preserving GoHighLevel's native functionality, component styling, and responsive layouts.

## Features

- Branded purple sidebar
- Poppins typography
- Custom luxury login page
- Purple and champagne gold color scheme
- Responsive login page design
- Isolated login CSS selectors
- Minimal interference with native GHL components

## Brand Guidelines

| Element | Value |
|---|---|
| Primary Purple | `#371C4B` |
| Secondary Purple | `#4D2D61` |
| Dark Purple | `#21132D` |
| Champagne Gold | `#C6A15B` |
| Off White | `#FFFEFC` |
| White | `#FFFFFF` |
| Font Family | Poppins |

## Customization Scope

### CRM Dashboard

- Purple sidebar background
- Poppins font family
- Native navigation states
- Native icon dimensions
- Native dropdown styling
- Native content backgrounds
- Native button styling

### Login Page

- Custom purple gradient background
- Champagne gold accents
- Customized logo dimensions
- Styled login card
- Custom sign-in button
- Button hover effects
- Input focus styling
- Mobile responsiveness

## Installation

1. Log in to your GoHighLevel agency account.
2. Switch to Agency View.
3. Navigate to Settings > Company.
4. Locate the Custom CSS field.
5. Back up the existing CSS.
6. Copy the contents of the CSS file.
7. Replace the existing Custom CSS.
8. Save the changes.
9. Perform a hard refresh using `Ctrl + Shift + R`.

## Resolved Issues

The following issues were addressed during development:

- Invisible sub-account names
- Oversized workflow settings icons
- Oversized automation update icons
- Login background appearing inside the CRM
- Unintended dashboard button styling
- Global CSS selector conflicts
- Duplicate font imports
- Unnecessary dropdown overrides
- Improper CSS formatting

## Development Principles

- Keep customization lightweight.
- Preserve native GoHighLevel functionality.
- Avoid unnecessary global selectors.
- Scope login styles to login-specific elements.
- Avoid overriding native icon dimensions.
- Minimize the use of `!important`.
- Maintain consistent brand typography.
- Prioritize compatibility and maintainability.

## Testing Checklist

Before deploying any CSS changes:

- [ ] Verify sidebar background and navigation.
- [ ] Verify sub-account switcher visibility.
- [ ] Verify workflow settings icons.
- [ ] Verify automation update icons.
- [ ] Verify payments page background.
- [ ] Verify dashboard appearance.
- [ ] Verify native buttons and dropdowns.
- [ ] Verify login page appearance.
- [ ] Verify desktop responsiveness.
- [ ] Verify mobile responsiveness.

## Troubleshooting

If visual issues occur:

1. Perform a hard refresh.
2. Test using an incognito browser window.
3. Inspect the affected element using browser DevTools.
4. Identify conflicting CSS selectors.
5. Apply targeted corrections.
6. Retest other affected pages.

Avoid applying global CSS fixes to resolve isolated component issues.

## Compatibility

This customization is designed for the GoHighLevel whitelabel CRM interface.

GoHighLevel may update its internal HTML structure, CSS classes, and interface components. Future platform updates may require adjustments to the custom stylesheet.

## Maintenance

Always maintain a backup of the last working CSS version before implementing changes.

Document significant updates and bug fixes through GitHub commits to simplify troubleshooting and version tracking.

## Version History

### v1.1.0 — CSS Optimization

- Isolated login page customization.
- Removed global background conflicts.
- Removed global header image sizing.
- Restored native CRM component styling.
- Preserved sidebar branding.
- Improved CSS maintainability.

### v1.0.0 — Initial Release

- Implemented purple sidebar branding.
- Integrated Poppins typography.
- Introduced luxury login page customization.

## Project Information

- Project: Leads2Elevate CRM
- Platform: GoHighLevel
- Technology: CSS3
- Maintainer: Miguel
- Project Type: Whitelabel Customization

---

Developed and maintained for Leads2Elevate.
