# Airyx High-Level Roadmap

I thought it would be useful to outline the broad strokes of achieving my vision for Airyx. Conceptually, we are building an OS that exports the macOS APIs to developers/apps and looks and feels similar but is built from different technologies that are readily available. This involves writing different back-ends to implement features of macOS. For example, DBus is currently used to communicate NSMenus to the global menu bar and may be used to implement XPC. SQLite is used to implement the LaunchServices database. Qt will likely be used to implement the widgets in AppKit and UIKit.

The end result will be something that behaves and looks very close to a Mac computer that can build & run applications written for macOS. Not every feature will be implemented, but the goal is to have enough that some typical applications will work.

## The strategy

Order is approximate.

- Introduce Cocoa APIs and framework support to FreeBSD -- _release 0.2.2 is here_
- Build a package repo with everything built against /usr, /System, and other desired paths
- Implement missing APIs such as LaunchServices and new frameworks to integrate with FreeBSD services like DBus
- Create a familiar-looking Desktop with top menu bar, Dock, Filer with support for .app bundles and LaunchServices -- _goal for release 0.3.0_
- Patch plasmashell to add a "system" menu and fake an "application" menu for non-Cocoa apps
- Package applications into .app bundles: VSCode, Firefox, Terminal, Calendar, Mail, System Preferences, TextEdit, etc. Some of these must be written.
- Implement .dmg support for app distribution
- Configure apps to store data in ~/Library instead of ~/.config and ~/.local/share
- Configure apps to use standard consistent keyboard shortcuts such as Cmd-C = Copy, Cmd-V = Paste, Cmd-X = Cut, Cmd-, = Preferences, etc as documented [here](https://developer.apple.com/design/human-interface-guidelines/macos/user-interaction/keyboard/)
- Build Qt5 with macOS flavor instead of FreeBSD flavor to get bundle support, ToCFString(), toNSString(), etc.
- Reimplement AppKit widgets using QtWidgets
- Consider reimplementing NSApplication using QApplication, other pieces of AppKit/Foundation using Qt
- Find/write a tool to build code using Xcode project files (pbxproj)
- Find/write a similar IDE to Xcode that understands ObjC++, C++, Swift and can build NIBs
- Get Swift to build/run (likely need to write a lot more frameworks for this)
- Figure out release update/patching process
- Support Homebrew to replace challenges with FreeBSD pkg updates?
- Start replacing apps with open-source Cocoa apps to find bugs & prove compatibility
- Implement hybrid ELF/Mach-O dynamic linker to support loading and linking between ELF executables/shared objects and Mach-O executables /dylibs
- Implement Mach system calls in the FreeBSD kernel to achieve binary compatibility (Machulator!)
- Unleash the singularity
- Profit

