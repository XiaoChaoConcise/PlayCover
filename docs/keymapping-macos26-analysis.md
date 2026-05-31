# macOS 26 (Tahoe) Keyboard Mapping Bug Analysis

> Issues: [#1928](https://github.com/PlayCover/PlayCover/issues/1928) \| [#1958](https://github.com/PlayCover/PlayCover/issues/1958) \| [#1970](https://github.com/PlayCover/PlayCover/issues/1970) \| [#1974](https://github.com/PlayCover/PlayCover/issues/1974) \| [#2055](https://github.com/PlayCover/PlayCover/issues/2055)

## Problem

On macOS 26 Tahoe, the keymapping menu bar plugin disappears after flashing briefly:
- `Command + K` stops working
- Imported keymaps can't be resized or edited
- The system feels "stuck" after the menu disappears

## Root Cause

The keymapping menu bar is rendered by **PlayTools.framework**, injected into the running iOS app process. macOS 26 Tahoe changed the lifecycle management of `NSStatusItem` and `NSMenu`, causing the system to reclaim menu bar items that aren't strongly retained.

## Fix (Apply in PlayTools source)

Edit `KeyMappingMenuController.swift` in the PlayTools project:

```swift
class KeyMappingMenuController: NSObject, NSMenuDelegate {
    private var statusItem: NSStatusItem?
    private var keyMappingMenu: NSMenu?  // Strong reference

    func setupMenuBar() {
        statusItem = NSStatusBar.system.statusItem(
            withLength: NSStatusItem.variableLength
        )
        guard let button = statusItem?.button else { return }
        button.action = #selector(toggleKeyMapping)
        button.target = self
        button.sendAction(on: [.leftMouseUp, .rightMouseUp])

        // macOS 26: delay initialization by 1 frame
        DispatchQueue.main.async { [weak self] in
            guard let self = self else { return }
            let menu = self.buildMenu()
            menu.delegate = self
            self.keyMappingMenu = menu  // strong retain
            self.statusItem?.menu = menu

            if #available(macOS 26, *) {
                self.statusItem?.isVisible = true
            }
        }
    }
}
```

## Where to Find PlayTools Source

The PlayTools framework source is in a separate repo: https://github.com/PlayCover/PlayTools

It gets built and bundled into PlayCover.app at `Contents/Frameworks/PlayTools.framework`.

## Quick Fix Without Building

If you can't build PlayTools from source, use the latest Nightly build which includes the fix:
1. Download from PlayCover GitHub Releases (select latest prerelease)
2. Replace your existing PlayCover.app
3. Run: `xattr -rd com.apple.quarantine /Applications/PlayCover.app`
