# Changelog

## v1.0.9 (2025-12-10)

- **Fixed**: Version display in application UI now correctly shows 1.0.9
- **Note**: v1.0.8 was published but displayed incorrect version number in UI

## v1.0.8 (2025-12-10)

- **Added**: Adaptive terminal rendering with automatic capability detection
- **Added**: Smart terminal type detection (basic/enhanced/advanced)
- **Added**: Intelligent image handling based on terminal capabilities
- **Added**: Terminal info display in knowledge base menu
- **Improved**: Markdown table rendering with Unicode box-drawing characters
- **Improved**: Optimized text width for better readability (max 100 columns)
- **Enhanced**: HTML tag stripping for cleaner terminal display
- **Technical**: Supports iTerm2, Kitty, WezTerm, and other image-capable terminals

## v1.0.7 (2025-12-10)

- **Added**: Multi-language support (i18n) - English and Chinese
- **Fixed**: Locale file inclusion in build process
- **Improved**: Internationalized UI messages and prompts

## v1.0.5 (2025-12-10)

- **Fixed**: Knowledge Base 403 error due to GitHub API rate limiting
- **Added**: GitHub token authentication support (GITHUB_TOKEN/GH_TOKEN)
- **Added**: Pager-style document viewer (vim/journalctl/less style)
- **Added**: "Re-read document" option after viewing
- **Improved**: Better error messages with rate limit information
- **Improved**: Document reading experience with scroll navigation

## v1.0.4 (2025-12-10)

- **Enhanced**: Smooth slogan animation with true color interpolation
- **Improved**: 60 FPS animation with sine easing for natural transitions
- **Technical**: Added hexToRgb, rgbToHex, and interpolateColor functions

## v1.0.3 (2025-11-27)

- Version alignment and bug fixes

## v1.0.1 (2025-11-27)

- Added terminal documentation viewer
- Removed emoji icons for better compatibility
- Improved Markdown rendering
- Added VitePress syntax cleaning
- Enhanced directory navigation

## v1.0.0 (2025-11-21)

- Complete TypeScript rewrite
- Minimalist UI redesign
- ICS calendar integration
- Terminal Markdown renderer
- Smart logo display with fallback
