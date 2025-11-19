# CLAUDE.md - AI Assistant Guide for OpenInPhone Chrome Extension

## Project Overview

**OpenInPhone** is a lightweight Chrome browser extension that generates QR codes for the currently active tab's URL. Users can scan the QR code with their mobile device to quickly transfer links from desktop to phone.

**Technology Stack:**
- Vanilla JavaScript (ES5 syntax)
- Chrome Extension Manifest V2
- QRious.js library for QR code generation
- HTML5 Canvas for rendering

## Repository Structure

```
OpenInPhone-ChromeExtension/
├── .git/                       # Git repository metadata
├── .gitattributes              # Git attributes configuration
├── .gitignore                  # Excluded files (IconDesign/, *.pem)
├── README.md                   # Project description
├── CLAUDE.md                   # This file - AI assistant guide
├── OpenInPhone.crx             # Packaged extension (distributable)
└── OpenInPhone/                # Main extension source directory
    ├── manifest.json           # Extension manifest (Manifest V2)
    ├── index.html              # Popup UI structure
    ├── index.js                # Main extension logic
    ├── index.css               # Popup styling
    ├── qrious.js               # QR code generation library (28KB)
    ├── icon16.png              # Extension icon (16x16)
    ├── icon48.png              # Extension icon (48x48)
    └── icon128.png             # Extension icon (128x128)
```

## Key Files Explained

### `OpenInPhone/manifest.json`
- **Purpose**: Chrome Extension configuration file
- **Manifest Version**: 2 (legacy, should be migrated to V3)
- **Key Permissions**: `tabs` - required to access current tab URL
- **Browser Action**: Displays popup from `index.html`
- **Icons**: Three sizes for different UI contexts

### `OpenInPhone/index.html`
- **Purpose**: Popup UI displayed when extension icon is clicked
- **Structure**: Minimal - single canvas element for QR code
- **Dependencies**: Loads `index.js` and `qrious.js`
- **Canvas Size**: 400x400px

### `OpenInPhone/index.js`
- **Purpose**: Main extension logic
- **Key Functions**:
  - `atDOMContentLoaded()`: Initializes on popup open
  - Uses Chrome APIs: `chrome.windows.getCurrent()` and `chrome.tabs.query()`
  - Creates QRious instance with current tab URL
- **QR Configuration**:
  - Size: 400x400px
  - Padding: 40px
  - Alpha: 0.8 (foreground & background)

### `OpenInPhone/qrious.js`
- **Purpose**: Third-party QR code generation library
- **Size**: ~28KB
- **Usage**: Creates QR codes on HTML5 canvas element

### `OpenInPhone/index.css`
- **Purpose**: Minimal styling for popup
- **Key Styles**: Sets min dimensions (400x400px) and transparent background

## Development Workflows

### Local Development Setup

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd OpenInPhone-ChromeExtension
   ```

2. **Load extension in Chrome**:
   - Navigate to `chrome://extensions/`
   - Enable "Developer mode" (top-right toggle)
   - Click "Load unpacked"
   - Select the `OpenInPhone/` directory

3. **Making changes**:
   - Edit files in `OpenInPhone/` directory
   - Click "Reload" button in `chrome://extensions/` after changes
   - Test by clicking extension icon in toolbar

### Testing Workflow

1. **Manual Testing**:
   - Open any webpage in Chrome
   - Click the OpenInPhone extension icon
   - Verify QR code appears in popup
   - Scan QR code with mobile device
   - Verify correct URL opens on phone

2. **Edge Cases to Test**:
   - Long URLs (>100 characters)
   - Special characters in URLs
   - HTTPS vs HTTP URLs
   - Local URLs (localhost, file://)
   - URLs with query parameters and fragments

### Building for Distribution

1. **Package the extension**:
   - Navigate to `chrome://extensions/`
   - Click "Pack extension"
   - Select `OpenInPhone/` directory
   - Generates `.crx` file and `.pem` key (DO NOT commit .pem)

2. **Publishing**:
   - Visit Chrome Web Store Developer Dashboard
   - Upload `.zip` of `OpenInPhone/` directory
   - Fill in store listing details

## Git Workflow

### Branch Naming Convention
- Feature branches: `claude/claude-md-<sessionid>-<unique-id>`
- Main development branch: Check git status for current branch
- DO NOT push to main/master without explicit permission

### Commit Guidelines
- Use clear, descriptive commit messages
- Format: `<type>: <description>`
  - Examples: `feat: add URL validation`, `fix: QR code sizing issue`, `docs: update README`
- Commit logical units of work (not partial implementations)

### Push Protocol
- Always push to feature branches first
- Use: `git push -u origin <branch-name>`
- Retry with exponential backoff on network failures (2s, 4s, 8s, 16s)
- Only branches starting with `claude/` and matching session ID will succeed

## Code Conventions

### JavaScript Style
- **ES Version**: ES5 (no arrow functions, const/let)
- **Naming**:
  - Variables: camelCase (`currentTabUrl`)
  - Constants: UPPER_SNAKE_CASE (`EVENT_DOM_CONTENT_LOADED`)
  - Functions: camelCase (`atDOMContentLoaded`)
- **API Usage**: Chrome Extension APIs (not WebExtensions polyfill)
- **Error Handling**: Currently minimal - consider adding try/catch blocks

### Code Patterns
1. **Event Listeners**: Document-level DOMContentLoaded for initialization
2. **Async Operations**: Callbacks (not Promises/async-await)
3. **Chrome APIs**: Window → Tabs query pattern for current URL

### Styling
- **Minimal CSS**: Only essential styles
- **Transparency**: Transparent background for native popup look
- **Fixed Dimensions**: 400x400px to match QR code canvas

## Architecture Patterns

### Extension Type: Browser Action Popup
- **Trigger**: User clicks extension icon
- **Lifecycle**: Popup opens → JS executes → QR generated → User scans → Popup closes
- **No Background Scripts**: All logic in popup (stateless)

### Data Flow
```
User clicks icon
  ↓
index.html loads
  ↓
index.js DOMContentLoaded fires
  ↓
chrome.windows.getCurrent()
  ↓
chrome.tabs.query() for active tab
  ↓
Extract URL from tab
  ↓
QRious generates QR code
  ↓
Render on canvas
  ↓
User scans with phone
```

## Security Considerations

### Current Security Posture
- ✅ Minimal permissions (only `tabs`)
- ✅ No network requests
- ✅ No data storage or transmission
- ✅ .pem files excluded via .gitignore

### Potential Improvements
- Validate URLs before QR generation
- Sanitize special characters
- Add CSP headers in manifest
- Consider migrating to Manifest V3 (V2 deprecated)

## Dependencies

### External Libraries
1. **QRious.js** (qrious.js)
   - Version: Unknown (check file for version info)
   - Purpose: QR code generation
   - Size: ~28KB
   - License: Check library documentation
   - Updates: Manually update file when needed

### Chrome APIs Used
- `chrome.windows.getCurrent()`: Get current browser window
- `chrome.tabs.query()`: Query for active tab in window
- Both require `tabs` permission in manifest

## Common Development Tasks

### Adding New Features
1. Check if new permissions needed (update manifest.json)
2. Implement logic in index.js
3. Update UI in index.html/index.css if needed
4. Test manually in browser
5. Commit and push to feature branch

### Updating QR Code Appearance
- Modify QRious configuration in index.js:17-24
- Available options: size, padding, background/foreground color, level (error correction)
- Reference: QRious documentation

### Migrating to Manifest V3
**Major changes required:**
- Update `manifest_version: 3`
- Replace `browser_action` with `action`
- Update permissions format
- Replace callbacks with Promises
- Update Chrome API calls to V3 equivalents

### Debugging
1. **Console Logs**: Open DevTools on popup (right-click → Inspect)
2. **Chrome API Errors**: Check extension errors in `chrome://extensions/`
3. **QR Code Issues**: Verify canvas rendering in Elements tab
4. **Permission Issues**: Check manifest.json permissions array

## Known Limitations

1. **Manifest V2**: Deprecated by Google (sunset Jan 2023 for Chrome Web Store)
2. **No Error Handling**: Chrome API calls lack error callbacks
3. **No URL Validation**: Assumes tab URL is always valid
4. **Fixed Size**: QR code size hardcoded (not responsive)
5. **No Customization**: Users cannot adjust QR appearance
6. **No History**: Doesn't save previously generated QR codes

## Future Enhancement Ideas

- [ ] Add URL validation and error messages
- [ ] Support custom QR code colors/styling
- [ ] Save QR code history
- [ ] Export QR code as image file
- [ ] Add keyboard shortcuts
- [ ] Support multiple URL formats (shortened, custom)
- [ ] Dark mode support
- [ ] Migrate to Manifest V3
- [ ] Add internationalization (i18n)
- [ ] Analytics/usage tracking (with privacy considerations)

## AI Assistant Guidelines

### When Making Changes
1. **Always read files before editing**: Use Read tool before Edit/Write
2. **Maintain ES5 compatibility**: No modern JS features (arrows, const/let, async/await)
3. **Test changes manually**: Provide clear testing instructions
4. **Update this document**: Keep CLAUDE.md current with codebase changes
5. **Follow git workflow**: Use designated feature branches only

### Code Quality Standards
- Add error handling for Chrome API calls
- Validate user inputs and URLs
- Use meaningful variable names
- Add comments for complex logic
- Keep functions small and focused

### Communication Style
- Provide file:line references for code locations
- Explain why changes are needed, not just what changed
- Note any breaking changes or migration steps
- Highlight security implications of changes

### Tool Usage Preferences
- Use Read for file operations, not `cat`
- Use Edit for modifications, not `sed`
- Use Write only for new files
- Use specialized tools over bash commands
- Run independent operations in parallel

## Resources

- [Chrome Extension Documentation](https://developer.chrome.com/docs/extensions/)
- [Manifest V2 Reference](https://developer.chrome.com/docs/extensions/mv2/)
- [Manifest V3 Migration Guide](https://developer.chrome.com/docs/extensions/mv3/intro/)
- [Chrome Extension APIs](https://developer.chrome.com/docs/extensions/reference/)
- [QRious.js GitHub](https://github.com/neocotic/qrious)

## Contact & Contributing

- Repository: OpenInPhone-ChromeExtension
- Current branch: `claude/claude-md-mi5sbtpfgmscantg-01PTZ9NT5X3UanUt3ssgbqfV`
- Issues: Report via GitHub issues (if available)

---

**Last Updated**: 2025-11-19
**Codebase Version**: 1.0.0 (from manifest.json)
**Maintained by**: AI Assistant (Claude)
