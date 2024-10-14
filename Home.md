# Multi-Aspect Signals NewGRF

![Sample image](sample-image.png)

Multi-aspect signals requires that [realistic train braking is enabled](https://github.com/JGRennison/OpenTTD-patches/wiki/Realistic-braking).

## GRF parameters

### Block signal style

Two different sets of graphics are available for normal block signals:

![Block signal: Traditional](block-traditional.png)![Block signal: New](block-new.png)

Short PBS signals are not available when using "New" block signals, because these use the same graphics.

### Show routing restrictions

When enabled, signals with an attached routing restriction program are shown with a blue signal post.

![Restricted signals](restricted.png)

### Signal aspect sequence

This sets the sequence of aspects used.

![3 aspect](3-aspect.png)![4 aspect British](4-aspect-british.png)![4 aspect Japanese](4-aspect-japanese.png)

When using the "Realistic train braking is aspect limited" setting, the distance that the train "driver" can determine from the signal depends on whether 3 or 4 aspect signalling is being used.
* 3 aspect signalling: Up to 2 signal blocks.
* 4 aspect signalling: Up to 3 signal blocks.

(If using [extra signal types](#extra-signal-types), see below for further details on how far ahead the train "driver" can "see").

### PBS signal height

Two different heights of PBS signal are available.

The short PBS signals are only available when the block signal style parameter is set to Traditional.

* Normal: Always use the normal size PBS signal graphics.
* Depending on available vertical clearance: Use short PBS signal graphics when the signal is under a low bridge, otherwise use the normal size graphics.
* Short: Always use the short PBS signal graphics.

![PBS signal height when using: Depending on available vertical clearance](pbs-signal-height.png)

## Extra signal types

### Shunt

![Shunt signals](shunt.png)

A shunt signal is a small signal usually mounted on the ground which either displays two horizontal red lights, or two diagonal white lights.

In real life these are mainly used for sidings/yards/shunting, or for permissive moves (where more than one train is in a section at once).  
The latter isn't supported by OpenTTD.

In game they are mostly useful as eye-candy/variety.

Shunt signals do not affect the signal aspect of normal aspect routes made to another signal through the shunt signal.  
(It can be useful to make shunt signals conditionally reserve through to make use of this).

When using the "Realistic train braking is aspect limited" setting, the distance that the train "driver" can determine from the signal
is limited to the next signal or end of line.

This does not cause the available distance that the train "driver" knows about to be shortened if the train had already passed a previous signal
which indicated a distance which is longer than that.

Shunt signals only support the two-way PBS and no-entry signal types.  
These are graphically the same, except that the no-entry signal type is always red.


### Shunt (opposite side)

This is the same as above, except that the shunt signal is drawn on the opposite side of the track.

This is mainly useful for signal layouts intended for reversing.


### Combined normal/shunt

![Shunt signals](combined.png)

Combined normal/shunt signals can display either a normal aspect, or a shunt aspect.

In real life these are mainly used for when both normal and shunt routes start from the same signal, or for permissive moves (where more than one train is in a section at once).  
The latter is not supported by OpenTTD.

When displaying a shunt aspect, prior multi-aspect signals treat the signal as red (i.e. a prior multi-aspect signal would display yellow, not double-yellow in UK 4-aspect mode).

When using the "Realistic train braking is aspect limited" setting, the distance that the train "driver" can determine from the signal
depends on the type of aspect that is displayed.

Similarly to shunt signals, this does not cause the available distance that the train "driver" knows about to be shortened.

Whether a normal or shunt aspect is displayed can be manually set using [routing restrictions](https://github.com/JGRennison/OpenTTD-patches/wiki/Signalling#advanced-actions).  
Otherwise it is automatically determined:
* Reservations which end at depots or another shunt signal default to shunt mode.
* Reservations which end at an end of line, but have a shunt signal facing the other way (i.e. a bay siding with a shunt signal to exit) default to shunt mode.
* Other cases default to normal mode.

### Banner repeater

![Banner repeaters](banner-repeater.png)

Banner repeaters are unconditionally reserve through.

Banner repeaters give advance warning of whether or not the next signal is red, without affecting the signal aspect of any other prior signals.

In real life these are often found at the near end of station platforms, when there is a signal at the far end of the platform, or in areas of reduced signal sighting visibility.

When using the "Realistic train braking is aspect limited" setting, this allows adding a repeater signal without shortening the maximum braking distance
that the train "driver" can determine from previous signals.
