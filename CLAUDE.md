# Claude Code Guidelines

See ~/claude/guidelines-personal.md for general guidelines.

## Project-Specific Notes

- **Firmware**: Zephyr RTOS, C, builds with `west build` in `zephyr_workspace/munin_app/`
- **Client**: Python 3.11+, system tray app using bleak for BLE
- **Protocol**: See PROTOCOL.md for BLE packet format
