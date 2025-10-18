# Updates: Trail Tracking and Target Distance/ETA

Date: 2025-10-18

This document describes the new features added to the GPS application: Trail Tracking (Turn On/Reset) and Target Distance/ETA on the offline map.

## Summary of Changes

- Trail Tracking controls on both Live and Offline maps
  - Turn On: start recording a red trail polyline of your movement
  - Reset: clear the current trail (with confirmation prompt)
  - Status indicator (ON/OFF)
- Trail recording logic on the server
  - Points recorded only when tracking is enabled and a valid GPS fix exists
  - Minimum movement threshold (~3 meters) to reduce noise
  - In-memory buffer (FIFO) capped at 5000 points
- Offline map enhancement: Target Distance & Walking ETA
  - Click anywhere on the offline map to set a target
  - Shows distance in km and miles, and walking time estimate at 5 km/h
  - Draws a dashed green line from current position to the target
  - Clear button to remove target and line

## How to Use

1) Start the system
- In the app UI, click "Start GPS & Server"
- Optionally use "GPS Assist (A-GPS)" to speed up fix

2) View a map
- Live map: click "Open Live Map" (http://localhost:5000/)
- Offline map: click "Load Saved Map" and select an area (opens http://localhost:5000/offline?bbox=...)

3) Trail Tracking (Live and Offline)
- Top-right overlay on the map has "Trail Tracking"
- Turn On: begins recording and drawing a red polyline of your route
- Reset: shows confirmation "This will erase the current trail record in progress."; upon confirmation, clears the trail so it starts fresh from the next valid GPS position
- Notes:
  - Trail is updated automatically as you move
  - Recording continues until you Reset or restart the server

4) Target Distance & Walking ETA (Offline map only)
- In the same overlay, under "Target Distance":
  - Click anywhere on the map to set a target point
  - The panel shows:
    - Distance from your current GPS position to the target (km and miles)
    - Estimated walking time using 5 km/h average pace
  - A dashed green line is drawn from your current position to the target
  - Clear button removes the target and the dashed line
- Requirements/Notes:
  - Requires a valid GPS fix (if you clicked before a fix, click again once position is available)
  - Currently implemented for the offline map page; can be added to the live map on request

## Technical Details

- Server Endpoints (internal use by the web UI):
  - GET /location: current GPS fix and metadata
  - GET /trail: returns { enabled: bool, points: [[lat, lon], ...] }
  - POST /api/trail_on: enables tracking (seeds with current fix if available)
  - POST /api/trail_reset: clears the recorded trail points

- Trail Recording Behavior:
  - Trail points are appended when a valid fix is present and tracking is enabled
  - Points are thinned using a 3-meter minimum spacing (Haversine distance)
  - Buffer is bounded to 5000 points (oldest points dropped first)
  - Data is held in memory only; no persistence to disk

- Offline Map Target/ETA:
  - Uses Haversine distance between current GPS position and the clicked target
  - Displays distance in km and miles
  - Walking ETA assumes a 5.0 km/h average pace
  - Drawn artifacts: target marker + dashed green polyline

## Known Limitations

- In-memory states:
  - Trail points and target overlay are not saved to disk; they reset on server restart
- GPS fix requirement:
  - Target computations require a valid GPS fix; otherwise the panel will indicate that GPS position isn’t available yet
- Browser caching:
  - If the UI doesn’t show new controls, perform a "hard refresh" (Ctrl+F5 / Cmd+Shift+R)

## Tips and Troubleshooting

- If port conflicts or stale processes occur, use "Force Stop All" in the app and then "Start GPS & Server" again
- Ensure you open the maps via the running server URLs (not static HTML files on disk)
- Use GPS Assist for faster fixes, especially after moving long distances or after cold starts

## Future Enhancements (ideas)

- Persist trail to a file (e.g., GPX) and reload on startup
- Add the Target Distance feature to the live map page
- Configurable walking speed, route-aware ETA (paths/elevation), or turn-by-turn guidance

---

If you need the same Target Distance feature on the live map, or want export/import of trails, open an issue or request and it can be added in a subsequent update.
