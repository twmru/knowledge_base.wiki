# Wayland vs X11

This article aims to be a description of pros and cons of Wayland and X11 protocols from _tiling window manager user perspective_.
This article won't show any deep technical details (or at least won't try to) about both protocol sets, but it will try give you
some information about how to use them, how to overcome common difficulties and which one to chose for yourself

## Before you start

### What are Wayland and X11?

They are both protocols for app-to-display server communication. In other words wayland and x11 are strictly defined standards and interfaces which describe the way how some graphical application can draw itself on screen, access keyboard or mouse, capture screen _etc_. You can refer to [this](https://en.wikipedia.org/wiki/Display_server) or [this](https://unix.stackexchange.com/questions/345344/difference-between-xorg-and-gnome-kde-xfce) article for more information

### Why should I care?

Actually, __you shouldn't care__ about it unless you experience any issues with you current graphical setup or you want to have some brief information about how this works internally. 

## Description

### X

[X](https://en.wikipedia.org/wiki/X_Window_System) is a set of protocols initially released in 1984 and it's latest version is 11, therefore we usually refer to X as X11. Latest version of this protocol was defined about 8 years ago. The most popular implementation of X11-compatible display-server is [Xorg](https://en.wikipedia.org/wiki/X.Org_Server).

X has a huge ecosystem and has a lot of different window managers, GUI toolkits and various applications built on top of it. X has a lot of documentation (though some of it may be outdated), answers to various answers of forums and is shipped by default in many GNU/Linux distributions.

### Wayland

[Wayland](https://wayland.freedesktop.org/) is a set of protocols initially released in 2008 and it was intended to be a simpler replacement for X. It has various versions of protocols (for example [sway](https://github.com/swaywm/sway) and `GNOME` have different screen capture protocols) and various implementations of display servers. Wayland is undergoing active development phase but it's already ready to use.

## Comparison

This part describes differences that these protocols (and their server implementations) have in a free manner.

### Wayland-X Compatibility

* **Wayland in X**  
  While almost every GUI toolkit is compatible with X, X users shouldn't worry about compatibility, but it's worth to notice that X has no builtin Wayland-compatibility layer. However you can run wayland-only apps in X running [Weston](https://unix.stackexchange.com/questions/482129/can-i-run-wayland-application-in-x) as an X client.

* **X in Wayland**  
  Wayland has a compatibility layer for X-only applications called Xwayland, which [claims to work faster](https://wayland.freedesktop.org/faq.html#heading_toc_j_7) than running apps natively under Xorg.

### GUI Toolkits compatibility

| GUI Toolkit       | Wayland             | X         |
|:------------------|---------------------|----------:|
| Chromium/Electron | Supported           | Supported |
| Clutter           | Supported           | Supported |
| EFL               | Supported           | Supported |
| Firefox/Gecko     | Supported           | Supported |
| GLEW              | Supported           | Supported |
| GLFW              | Supported           | Supported |
| GTK 2             | Xwayland            | Supported |
| GTK 3             | Supported           | Supported |
| Qt                | Supported           | Supported |
| SDL 2             | Supported           | Supported |
| tcl/tk            | Supported via SDL 2 | Supported |
| winit             | Supported           | Supported |

### Efficiency

In Linux AMD64, graphics rendering stays [almost equal](https://www.phoronix.com/scan.php?page=article&item=firefox-75-wayland&num=1) for every browser and app, while idle power consumption in Wayland is [slightly lower](https://www.phoronix.com/scan.php?page=article&item=gnome-326-x11way&num=1).

### Screen tearing

In X, vertical synchronization is achieved through external programs called __compositors__. There are only two popular compositors for X: `compton` and it's modern fork `picom`. However [they still have](https://github.com/yshui/picom/issues?q=tearing+is%3Aopen) issues with screen tearing which means that screen tearing is still possible in X.

Wayland has different approach to this problem, where compositor and window manager are not separated like in X, but are a single program. This approach lets Wayland work **without tearing** even in Xwayland or on 4k displays.

### GPU Support

`wlroots` driven window managers have [support](https://github.com/swaywm/sway/wiki#nvidia-users) for proprietary `nvidia` drivers, but only via GBM interface.

### Font rendering

Font rendering is known to work better in wayland, but some window managers (`sway` for example) don't support rendering of xorg bitmap fonts. This means that window decorations and swaybar can't have xorg bitmap fonts, while other applications can. However, it is possible to convert xorg bitmap format to `otb` format, so this is not really an issue.

### Network transparency

X11 has some different builtin ways to use desktop remotely (for example X11 forwarding in `ssh`). Wayland has no builtin ways, but network transparency can be achieved through some external tools with their protocols, considering `VNC` via [WayVNC](https://github.com/any1/wayvnc) or has it's own implementations of `RDP` servers and clients or even `waypipe` which is similar to ssh X11 forwarding.

Note that Wayland currently does not support servers for popular remote-desktop programs such as Team Viewer or Anydesk, but Wayland supports clients for these tools.

### Security

Wayland offers much more control on buffer and keyboard access than X.

| Ability                          | Wayland             | X                 |
|:---------------------------------|---------------------|-------------------|
| App buffer recording             | Needs privilege     | Any app           |
| Keylogging                       | Needs privilege     | Any app           |
| Overlay app                      | Any app*            | Any app           |
| Running app under different user | [wsudo](https://github.com/twmru/scripts/blob/main/sway/wsudo)   | Any user, any app |
| Screen recording                 | Any app*            | Any app           |
| Window manager isolation**       | Via [Cage](https://github.com/Hjdskes/cage) | No WM isolation |

> (*) only via `wlr-unstable` protocol family  
> (**) running app in a separate child window manager without access to parent window manager

### Screen recording

Due to Wayland's security model, it has some issues with screen recording. For example, `wlr-unstable` protocol family has no protocol for single app's screen buffer recording. However, almost every app can be recorded by running it in Xwayland.

| Application                      | Wayland                                                                  | X                 | Access model             |
|:---------------------------------|--------------------------------------------------------------------------|-------------------|-------------------------:|
| Just screen recording            | [wf-recorder](https://github.com/ammen99/wf-recorder)                    | A lot of ways     | -                        |
| Screenshots                      | `slurp + grim` or flameshot                                              | A lot of ways     | -                        |
| Zoom / Discord                   | v4l2+wf-recorder or Xwayland                                             | Native            | Records buffer directly  |
| OBS                              | [wlrobs](https://hg.sr.ht/~scoopta/wlrobs)                               | Native            | -                        |
| Firefox / Chromium               | [xdg-desktop-portal](https://github.com/emersion/xdg-desktop-portal-wlr) | Native            | xdg-desktop-portal proto |

### Ricing

`conky` for X has an analog for wayland called [nwg-wrapper](https://github.com/nwg-piotr/nwg-wrapper) and [eww](https://github.com/elkowar/eww). Rounded corners are available in sway fork `sway-borders`. Every window transparency is not available in `sway`, however, wms like [hyprland](https://hyprland.org/) support it.

### WM Animations

[InstantWM](https://github.com/instantOS/instantWM) in X, has analog in Wayland called [Wayfire](https://github.com/WayfireWM/wayfire).
Another popular option is [hyprland](https://hyprland.org/).

### Others

In every other desktop-user aspect, Wayland and X have almost the same behavior.