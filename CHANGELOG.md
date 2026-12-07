# Changelog

## 2.0.1

- The corner where the horizontal and vertical scrollbars meet uses the theme's background color. It was always white, which showed as a white square in dark themes such as `material`.

## 2.0.0

- Install the `CodeMirror` library using a Swift Package Manager version requirement. Version 1.0.0 supported manual integration and predates the package manifest.
- The bundled editor moves from CodeMirror 5.52.2 to 5.65.21. Language modes and addons load after their dependencies. The four bundled theme stylesheets retain their existing colors.
- When migrating from 1.0.0, pass a theme name such as `"material"` or `"base16-light"` to `setThemeName(_:)`. Its argument changed from `Bool` to `String`.
- On iOS, `CodeMirrorWebView` loads its bundled resources and sizes the editor to the width of the view. Manual integrations can copy the Swift file and resource bundle into the app target.
