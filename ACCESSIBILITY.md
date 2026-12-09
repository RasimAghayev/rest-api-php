# Accessibility Statement

## Commitment

rest-api-php is committed to ensuring digital accessibility for people with disabilities. We are continually improving the user experience for everyone and applying the relevant accessibility standards.

## Conformance Status

**Target Standard**: [WCAG 2.1 Level AA](https://www.w3.org/WAI/WCAG21/quickref/)

**Current Status**: Partially Conformant — We are actively working toward full conformance.

## Supported Environments

### Browsers (Latest 2 Versions)

- Chrome / Edge (Chromium)
- Firefox
- Safari
- Mobile Safari (iOS)
- Chrome for Android

### Assistive Technologies

- **Screen Readers**: NVDA, JAWS, VoiceOver, TalkBack
- **Voice Control**: Windows Voice Access, macOS Voice Control
- **Screen Magnifiers**: Windows Magnifier, macOS Zoom
- **Keyboard Navigation**: Full support

### Operating Systems

- Windows 10/11
- macOS 12+
- Linux (Ubuntu 20.04+, Fedora 35+)
- iOS 15+
- Android 12+

## Known Limitations

We are aware of the following accessibility barriers:

| Area | Limitation | Status | Workaround |
|------|------------|--------|------------|
| Legacy UI components may lack full ARIA labeling | Some older components have incomplete screen-reader support | In Progress | Use keyboard navigation alternatives where available |
| Color contrast in charts | Some chart colors may not meet WCAG 2.1 AA contrast ratios | In Progress | Data is also available in tabular form |

*This table is updated with each major release.*

## Accessibility Features Implemented

- [ ] Semantic HTML5 structure
- [ ] ARIA labels and roles where needed
- [ ] Focus indicators (visible, 3:1 contrast minimum)
- [ ] Keyboard navigation (all interactive elements reachable)
- [ ] Skip to main content link
- [ ] Color contrast ratios (4.5:1 text, 3:1 UI components)
- [ ] Responsive text sizing (supports 200% zoom)
- [ ] Alternative text for images
- [ ] Captions/transcripts for media
- [ ] Form labels and error associations
- [ ] Language declaration and changes
- [ ] Consistent navigation and identification

## Testing Methodology

We test accessibility using:

1. **Automated**: axe-core, Lighthouse, WAVE
2. **Manual**: Keyboard-only navigation, screen reader testing
3. **User Testing**: With disability community members (periodic)

## Reporting Barriers

If you encounter an accessibility barrier:

1. **GitHub Issue**: Use the [issue template](https://github.com/RasimAghayev/rest-api-php/issues/new?template=bug.md) with label `accessibility`
2. **Email**: accessibility@rasimaghayev.com

Please include:
- Description of the barrier
- Steps to reproduce
- Assistive technology used (screen reader, browser, OS)
- Severity impact on your usage

## Response Timeline

| Severity | Acknowledgment | Fix Target |
|----------|----------------|------------|
| Critical (blocks primary task) | 24 hours | Next patch release |
| High (significant difficulty) | 72 hours | Next minor release |
| Moderate (workaround exists) | 1 week | Next major release |
| Low (minor annoyance) | 2 weeks | Backlog |

## Compliance References

- [WCAG 2.1 AA](https://www.w3.org/WAI/WCAG21/quickref/)
- [Section 508](https://www.section508.gov/)
- [EN 301 549](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/02.01.01_60/en_301549v020101p.pdf)

## Feedback

We welcome feedback on accessibility. Contact us at accessibility@rasimaghayev.com or open a GitHub Discussion.
