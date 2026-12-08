# Disable Various System Restrictions
### Disable SIP:
```
csrutil disable
```

### Disable SSV:
```
csrutil authenticated-root disable
```

### Disable Gatekeeper:
```
sudo spctl --master-disable
```

### Bootargs:
```
sudo nvram boot-args="-v"
```

Permissive security, disable kernel kext signing, disable ktrr, disable boot arg restrictions, disable ssv, allow remote mdm:
```
bputil -nkcasm
```

# Essential Defaults

### Faster Dock Hiding:
```
defaults write com.apple.dock autohide-delay -float 0 && defaults write com.apple.dock autohide-time-modifier -int 0 && killall Dock
```

### Revert:
```
defaults delete com.apple.dock autohide-delay && defaults delete com.apple.dock autohide-time-modifier && killall Dock
```

---

### Disk Warning Disable:
```
sudo defaults write /Library/Preferences/SystemConfiguration/com.apple.DiskArbitration.diskarbitrationd.plist DADisableEjectNotification -bool true && sudo pkill diskarbitrationd
```

### Revert:
```
sudo defaults delete /Library/Preferences/SystemConfiguration/com.apple.DiskArbitration.diskarbitrationd.plist DADisableEjectNotification && sudo pkill diskarbitrationd
```

---

### Show Hidden Files Always:
```
defaults write com.apple.finder AppleShowAllFiles -bool true && killall Finder
```

### Revert:
```
defaults delete com.apple.finder AppleShowAllFiles && killall Finder
```

---

### Disable Transparency Indicator Live Activity (macOS 27.3b3+):
```
defaults write com.apple.liveactivitiesd AppAuthorizationRecords -dict-add com.apple.accessibility.AXVisualSupportAgent -int 0
```

### Revert: 
```
defaults export com.apple.liveactivitiesd - | plutil -remove 'AppAuthorizationRecords.com\.apple\.accessibility\.AXVisualSupportAgent' -o - - | defaults import com.apple.liveactivitiesd -
```
Source: https://x.com/itspdfu/status/2127961408776122868

---

### Disable Transparency Indicator Menu Bar (macOS 27.3b3+): 
```
defaults -currentHost write com.apple.accessibility.AXVisualSupportAgent "NSStatusItem VisibleCC Item-0" -bool false
```

### Revert: 
```
defaults -currentHost delete com.apple.accessibility.AXVisualSupportAgent "NSStatusItem VisibleCC Item-0"
```
Source: https://x.com/itspdfu/status/2127961408776122868

### Disable Transparency Indicator Menu Bar (macOS 27.3 RC+) (SIP off Required): 
```
sudo launchctl disable gui/$(id -u)/com.apple.accessibility.AXVisualSupportAgent
```

### Revert: 
```
sudo launchctl enable gui/$(id -u)/com.apple.accessibility.AXVisualSupportAgent
```

---

### Remove macOS 27 Siri bubble when typing:
```
sudo mkdir -p /Library/Preferences/FeatureFlags/Domain
```
```
sudo defaults write /Library/Preferences/FeatureFlags/Domain/WritingTools LightweightUI_macOS -dict Enabled -bool false
```
Source: https://www.reddit.com/r/MacOSBeta/comments/1vzvb9q/heres_how_to_disable_siris_new_floating_button

### Revert:
```
sudo defaults delete /Library/Preferences/FeatureFlags/Domain/WritingTools LightweightUI_macOS
```
Or delete the entire folder:
```
sudo rm -rf /Library/Preferences/FeatureFlags
```

---

### Remove macOS 27 "Ask Siri" context menu:
```
codes=(soft apwn exit loca lock logo rlgo rcnt rrst rest rsdn shut slep spro syss)
args=(-int 0)

for code in "${codes[@]}"; do
  hex=$(printf %s "$code" | xxd -p -u)
  args+=(-int "$((16#$hex))")
done

defaults write -g NSAppleMenuAllowedItems -array "${args[@]}"
```
Source: https://www.reddit.com/r/MacOS/comments/1wgyc9q/tired_of_seeing_ask_siri_on_every_context_menu

### Revert:
```
defaults delete -g NSAppleMenuAllowedItems
```

---

### Remove Mail Siri formatting bar (macOS 27.2b1+):
```
sudo mkdir -p /Library/Preferences/FeatureFlags/Domain
```
```
sudo defaults write /Library/Preferences/FeatureFlags/Domain/WritingTools FormattingBar_macOS -dict Enabled -bool false
```
Source: https://www.reddit.com/r/MacOSBeta/comments/1v0zf7v/apple_working_on_redesigned_formatting_bar_for

### Revert:
```
sudo defaults delete /Library/Preferences/FeatureFlags/Domain/WritingTools FormattingBar_macOS
```
Or delete the entire folder:
```
sudo rm -rf /Library/Preferences/FeatureFlags
```

# Other Defaults

### Key Repeat Enabled:
```
defaults write -g ApplePressAndHoldEnabled -bool false
```

### Revert:
```
defaults delete -g ApplePressAndHoldEnabled
```

---

### Notification for Crash Reports:
```
defaults write com.apple.CrashReporter UseUNC 1
```

### Revert:
```
defaults delete com.apple.CrashReporter UseUNC
```

---

### Disable Font Smoothing:
```
defaults -currentHost write -g AppleFontSmoothing -int 0
```

### Revert:
```
defaults -currentHost delete -g AppleFontSmoothing
```

---

### Enable Metal HUD:
```
launchctl setenv MTL_HUD_ENABLED 1
```

### Revert:
```
launchctl unsetenv MTL_HUD_ENABLED
```

---

Other Defaults: https://macos-defaults.com/dock/autohide-delay.html

Swap to Graph from EWS (macOS 27.3b2+): https://www.reddit.com/r/MacOSBeta/comments/1xyv54i/macos_273_beta_2_you_can_now_migrate_existing

macOS 27.3 Beta 2 Changes: https://www.reddit.com/r/MacOSBeta/comments/1xy8ni9/heres_how_to_disable_all_new_full_disk_access

macOS Tahoe Window Styling: https://www.reddit.com/r/MacOS/comments/1umxndl/i_built_an_app_to_modify_macos_windows_and_bring

## Parallels Flags:
```
vm.efi.secureboot=0
```

```
video.hw_pointer=0
```

## Folders to check when reducing System Data: (Please don't do this)
```
sudo rm -rf ~/Libary/Caches
```
```
sudo rm -rf /private/var/db/diagnostics/*
```
```
sudo rm -rf /private/var/folders/_p/*
```
```
sudo rm -rf /Libary/Logs/*
```
```
sudo rm -rf /private/var/db/uuidtext/*
```

## Custom Screen Saver:
```
/Library/Application Support/com.apple.idleassetsd/Customer/4KSDR240FPS
```

https://youtu.be/TSOQLyqEL8U?si=eLZE1w0z9I452DG6

## Development Kernel Stuff:

https://developer.apple.com/download/all/?q=Kernel%20Debug%20Kit

https://kernelshaman.blogspot.com/2021/02/building-xnu-for-macos-112-intel-apple.html

```
kmutil create -a arm64e -z -V development -n boot \
-B DevKernel.kc \
-k /Library/Developer/KDKs/KDK_26.0_25A5279m.kdk/System/Library/Kernels/kernel.development.t6041 \
-r /System/Library/Extensions \
-r /System/Library/DriverExtensions \
-x \
$(kmutil inspect -V release --no-header | awk '{print " -b "$1; }')
```

## macOS Boot Logo File:
```
/System/Library/PrivateFrameworks/LoginUIKit.framework/Versions/A/Resources/Assets.car
```

## macOS Jailbreak Guide:

https://github.com/falchion10/macOS-Jailbreak

## Bypass apps not opening
1. ```xattr -cr Application.app```
2. ```sudo codesign --force --deep --sign - Application.app```
3. adhoc sign with Sentinel: https://github.com/alienator88/Sentinel

## Login Items & Extensions
https://support.apple.com/en-au/guide/deployment/depdca572563/web

```sfltool resetbtm``` - Removes "Open at Login" items, resets "Extensions"

Probably not worth using unless something major happens to the install. Definetely not worth it to remove a single entry from "Background App Activity".

## Resolution Numbers (16-inch PROLED):

### Base macOS Res:
```
3472×2266
```

### Base More Space:
```
4128×2694
```

### More Space 16:10:
```
4128×2580
```

### 4K+:
```
3840x2400
```

### 1440p+:
```
2560x1600
```

### 1080p+:
```
1920x1200
```

## Disable XProtect and MRT 
```
sudo mv /Library/Apple/System/Library/CoreServices/MRT.app /Library/Apple/System/Library/CoreServices/MRT.app.backup
```
```
sudo mv /Library/Apple/System/Library/CoreServices/XProtect.app /Library/Apple/System/Library/CoreServices/XProtect.app.backup
```
```
sudo mv /Library/Apple/System/Library/CoreServices/XProtect.bundle /Library/Apple/System/Library/CoreServices/XProtect.bundle.backup
```
```
sudo mv /System/Library/PrivateFrameworks/XprotectFramework.framework /System/Library/PrivateFrameworks/XprotectFramework.framework.backup
```
