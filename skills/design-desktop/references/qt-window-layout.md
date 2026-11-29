# Qt Widgets window layout and navigation

Use this reference for PySide6 or Qt Widgets layout, resizable panes, sidebar
navigation, or custom icons. Use the project's existing widgets and styling.

- Use layouts and size policies to let views grow or shrink with the window and
  user font size. For a side panel, decide what remains reachable when it is
  collapsed or the main view reaches its minimum useful width. Keep essential
  controls visible or reachable by scrolling.
- For collapsible navigation, preserve the current page and its selected item.
  Name icon-only destinations, expose the selected state, and check tab order
  and focus through collapse and expand. Give the toggle a name that describes
  its current action. Keep focus on the toggle or another usable control if the
  focused item is hidden.
- Use existing icons or vector assets where appropriate. For static raster
  icons, provide the resolution the target display needs and let Qt select the
  asset. Check icon legibility at normal and scaled sizes.

Exercise resize and the keyboard path with realistic labels and content.
Check the affected window at the smallest supported size or relevant scale.
Qt's scale-factor override can exercise layout without a second monitor.
Report which scale and visual environment were actually checked.

[Qt layouts](https://doc.qt.io/qt-6/layout.html)
· [Qt accessibility](https://doc.qt.io/qt-6/accessible.html)
· [Qt high DPI](https://doc.qt.io/qt-6/highdpi.html)
