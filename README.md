<img alt="CodeMirror-Swift" width="80%" src="screenshots/logo.png">

CodeMirror-Swift wraps [CodeMirror 5.65.21](https://codemirror.net/5/) in a Swift `WKWebView`. Development continues independently in [gewill/CodeMirror-Swift](https://github.com/gewill/CodeMirror-Swift). The project originated at [ProxymanApp/CodeMirror-Swift](https://github.com/ProxymanApp/CodeMirror-Swift).

![CodeMirror editor showing syntax-highlighted text](screenshots/screenshot.png)

## Apps that use CodeMirror-Swift

- [SwiftyModel](https://apps.apple.com/us/app/swiftymodel/id1594180242?mt=12) uses the editor for JSON input and generated Swift models on macOS.
- [Proxyman](https://proxyman.com/) is the HTTP debugging app for which the wrapper was originally developed.

## Installation

In Xcode, add `https://github.com/gewill/CodeMirror-Swift.git` as a package dependency, choose version `2.0.0` or later within the 2.x series, and add the `CodeMirror` product to your target.

For manual integration, copy [CodeMirrorWebView.swift](Sources/CodeMirror/CodeMirrorWebView.swift) and [CodeMirrorView.bundle](Sources/CodeMirror/CodeMirrorView.bundle) into your target. Add the bundle to the app target’s Copy Bundle Resources phase.

## Usage

To display JSON in a `CodeMirrorWebView`, set its MIME type and content. Select a loaded theme by name.

```swift
codeMirrorView.setMimeType("application/json")
codeMirrorView.setContent(#"{"message": "Hello"}"#)
codeMirrorView.setThemeName("material")
```

The [macOS example project](examples/CodeMirror-Swift-Example/CodeMirror-Swift-Example.xcodeproj) uses the local package.

## Addons and themes

Enable addons in the bundle’s [index.html](Sources/CodeMirror/CodeMirrorView.bundle/Contents/Resources/index.html). For additional themes, put the stylesheet in the [theme directory](Sources/CodeMirror/CodeMirrorView.bundle/Contents/Resources/theme), load it in `index.html`, and pass the theme name to `setThemeName(_:)`. See the [CodeMirror 5 manual](https://codemirror.net/5/doc/manual.html).

## Credits and license

CodeMirror-Swift was originally developed by [Proxyman](https://proxyman.io) and is distributed under the [MIT License](LICENSE). The bundled editor, addons, and modes come from the [CodeMirror 5.65.21 npm package](https://www.npmjs.com/package/codemirror/v/5.65.21). The original project also credits Pierre-Olivier Latour’s [CodeMirrorView](https://github.com/swisspol/CodeMirrorView).
