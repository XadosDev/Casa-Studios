# Changelog

## 1.0.1 - 2026-06-20

### Added
- Restricted dimensions support (block admin duty in specific dimensions)
- Auto-disable when entering restricted dimension
- Config categories (Config, Webhooks, Outfits)
- @param/@return function documentation
- QB-Core framework implementation

### Changed
- Admin outfits moved to separate file (shared/outfits.lua)
- Discord webhook URL now uses server.cfg convars for security
- Removed deprecated ESX event fallback
- Debug and L functions now globally available

### Fixed
- Fixed missing closing bracket in config.lua
- Fixed server-side locale function

## 1.0.0 - 2026-06-20

### Added
- Initial release of casa_aduty
- Multi-framework support (ESX, QB-Core, Standalone)
- Admin duty toggle command
- Configurable admin outfits for different ranks
- Godmode activation when admin duty is enabled
- Auto-disable on player death
- Auto-disable on player disconnect
- Server-side permission validation
- Automatic update checker
- Multi-language support (German, English)
- Notification system integration
