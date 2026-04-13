## Disregard this, a companion app is in the work, to support this...
Winbox4 for mac, does not support URI handler, so here is a simple wrapper to launch winbox, and pre-fill ip address and port.

It is a apple script, that launches winbox, and enters the address.

Install it by running all below in a terminal:

***
```
cat > /tmp/corebit-winbox-handler.applescript <<'EOF'
on open location this_URL
	set cleanValue to do shell script "printf %s " & quoted form of this_URL & " | sed 's#^corebit-winbox://##'"

	do shell script "/usr/bin/open -na " & quoted form of "WinBox"
	delay 1.5

	tell application "WinBox" to activate
	delay 0.2

	tell application "System Events"
		keystroke "a" using command down
		delay 0.2

		repeat with c in characters of cleanValue
			keystroke (contents of c)
			delay 0.03
		end repeat
	end tell
end open location
EOF

rm -rf /Applications/CorebitWinboxHandler.app
osacompile -o /Applications/CorebitWinboxHandler.app /tmp/corebit-winbox-handler.applescript

/usr/libexec/PlistBuddy -c "Set :CFBundleIdentifier dk.corebit.winboxhandler" /Applications/CorebitWinboxHandler.app/Contents/Info.plist 2>/dev/null || \
/usr/libexec/PlistBuddy -c "Add :CFBundleIdentifier string dk.corebit.winboxhandler" /Applications/CorebitWinboxHandler.app/Contents/Info.plist

/usr/libexec/PlistBuddy -c "Delete :CFBundleURLTypes" /Applications/CorebitWinboxHandler.app/Contents/Info.plist 2>/dev/null || true
/usr/libexec/PlistBuddy -c "Add :CFBundleURLTypes array" /Applications/CorebitWinboxHandler.app/Contents/Info.plist
/usr/libexec/PlistBuddy -c "Add :CFBundleURLTypes:0 dict" /Applications/CorebitWinboxHandler.app/Contents/Info.plist
/usr/libexec/PlistBuddy -c "Add :CFBundleURLTypes:0:CFBundleURLName string Corebit Winbox URL" /Applications/CorebitWinboxHandler.app/Contents/Info.plist
/usr/libexec/PlistBuddy -c "Add :CFBundleURLTypes:0:CFBundleURLSchemes array" /Applications/CorebitWinboxHandler.app/Contents/Info.plist
/usr/libexec/PlistBuddy -c "Add :CFBundleURLTypes:0:CFBundleURLSchemes:0 string corebit-winbox" /Applications/CorebitWinboxHandler.app/Contents/Info.plist

xattr -dr com.apple.quarantine /Applications/CorebitWinboxHandler.app 2>/dev/null || true
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -f /Applications/CorebitWinboxHandler.app
```
After that, go to settings / Security / Accessibility and add CoreBitWinboxHandler.app to the list.
Then go to apps, and open the app CoreBitWinboxHandler. It will not do anything, but it has to be run to enable the URI scheme.
If you get any security warnings, then allow it.
Now, you can use the type Winbox (CoreBit) in Connections i CoreBit to open winbox.

The script can easily be modified to do more, like enter a password, and press enter. Feel free to modify it.