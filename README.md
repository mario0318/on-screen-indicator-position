# On-Screen Indicator Position

Move Windows 11's volume, brightness and other on-screen indicators to any
corner, edge center or the center of the screen. Give each type its own position
and offsets, or hide the ones you don't want to see.

The brightness indicator at the middle of the right edge:

![Indicator at middle right](https://raw.githubusercontent.com/mario0318/windhawk-mods/3685cdf56c55ba8cb3398b1cf9e35b5e95e68eb1/on-screen-indicator-position/middle-right.jpg)

## Positions and offsets

```
 Top left        Top center        Top right
 Middle left     Center            Middle right
 Bottom left     Bottom center     Bottom right
```

**Position** is the main position. Under **Position per indicator**, choose a
different position for any indicator that needs one. **Same as the main position**
follows the main setting. **Windows default** keeps the position Windows chose;
offsets still apply.

Offsets move an indicator from its chosen position. Positive horizontal values
move it right, and positive vertical values move it down. Negative values move
it the other way. Values are pixels at 100% display scaling; an offset of 20
becomes 30 pixels at 150%. The indicator stays inside the area Windows provides
for it, so large offsets stop at the edge.

Under **Offsets per indicator**, choose **Use this offset** for either direction
to replace the main offset. A custom value of 0 removes that direction's offset.
The other direction can still use the main offset.

Volume at the top left and brightness in the center, shown in separate photos
because Windows displays one indicator at a time:

![Volume top left, brightness center](https://raw.githubusercontent.com/mario0318/windhawk-mods/628f80317652209d3feed54eadf9c329e77b04a7/on-screen-indicator-position/per-indicator.jpg)

**Virtual desktop name** controls the name popup shown when switching desktops.
**Other indicators** covers the remaining text popups. If you used **Other
indicators** for the desktop name before version 1.4.0, copy that position to
**Virtual desktop name**.

## Hide individual indicators

Choose **Hidden** under **Position per indicator** to hide that type on every
monitor. Changing volume or brightness still works. Choose any position to show
it again. Display profiles cannot change whether an indicator is hidden.

Some Windows builds may not support hiding every type. If an indicator still
appears, check the mod log for a message about unavailable hiding.

## Display profiles

Profiles apply different positions and offsets for different display setups.
They change placement on the monitor Windows already chose, so they cannot move
an indicator to another monitor.

Enable a profile and choose which monitor, active monitor count and indicator
it should match. All conditions must match. Leave the monitor name empty, the
count at 0 or the indicator on **All indicators** to skip that condition.
Monitor names match part of the name and ignore letter case. Enable mod logging
and trigger an indicator to see its monitor name in the log.

The first enabled matching profile applies. Settings left on **Keep the indicator
position** or **Keep the indicator offset** use the main or per-indicator value;
they do not take values from later profiles. For example, a profile can move the
volume indicator when a dock is connected without changing the other indicators.

To choose which monitor shows an indicator, use [Volume control open
location](https://windhawk.net/mods/volume-control-open-location). It works with
this mod. If offsets or monitor-specific profiles use the wrong display, try
disabling the monitor-selection mod to check for a conflict.

## Timing and animation

**Seconds on screen** sets the automatic dismissal delay from 1 to 60 seconds.
Leave it at 0 to use Windows' timing. It does not keep an indicator visible if
Windows replaces or dismisses it for another reason, and it may have no effect
on Windows builds that use a different timer.

**Skip the slide out animation** makes the indicator disappear instead of sliding
away. It does not change the slide-in animation. If the slide-in direction looks
wrong for your chosen position, try changing **Position of on-screen indicators**
under **Settings > System > Notifications**, if your Windows build offers it.

## Compatibility and limitations

Tested on Windows 11 build 26200 (25H2) x64 with displays at 100% and 150%
scaling. ARM64 support was checked against disassembly, but has not been tested
on hardware.

Windows updates can change how indicators work. If the mod cannot identify all
indicator types, per-indicator positions and offsets are ignored. Profiles for
**All indicators** can still apply, and hiding can still work for types the mod
can hide. If the virtual desktop name cannot be identified separately, it uses
**Other indicators** settings. Check the mod log when a setting has no effect.

When indicators use different positions, the previous one may briefly flash at
the new position before the next one appears. Windows reuses the same indicator
window. Skipping the slide out animation can make this more noticeable.

## Credits

The placement hook is based on [Volume control open
location](https://windhawk.net/mods/volume-control-open-location) and
[Taskbar primary on secondary
monitor](https://windhawk.net/mods/taskbar-primary-on-secondary-monitor).

## Issues

Report bugs and request features on the [issues
page](https://github.com/mario0318/on-screen-indicator-position/issues).

Install it from [Windhawk](https://windhawk.net/mods/on-screen-indicator-position). Report bugs in [Issues](https://github.com/mario0318/on-screen-indicator-position/issues).
