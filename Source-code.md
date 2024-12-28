To build from source-code, you can clone this Git repository locally.

If you plan to contribute, then make a fork of this repository (ideally on GitHub so that you can easily do pull requests back to the original one) and then clone your forked repository locally to work on it.

## Dependencies

### GetIt Packages
need to install via "Tools/GetIt Package Manager" in Delphi IDE:
* [TFrameStand](https://getitnow.embarcadero.com/tframestand/)
* [SVGIconImageList](https://getitnow.embarcadero.com/svgiconimagelist-vcl-and-fmx/)
* [CodeSite Express](https://getitnow.embarcadero.com/codesite-express/)

### Boss Packages
need to install via [Boss Package Manager](https://github.com/HashLoad/boss/releases/latest) (and/oryou can use [Boss Experts](https://getitnow.embarcadero.com/boss-experts/) from GetIt to see a UI for it in the IDE)
* [Zoomicon.Generics.Delphi](https://github.com/Zoomicon/Zoomicon.Generics.Delphi)
* [Zoomicon.Helpers.RTL.Delphi](https://github.com/Zoomicon/Zoomicon.Helpers.RTL.Delphi)
* [Zoomicon.Helpers.FMX.Delphi](https://github.com/Zoomicon/Zoomicon.Helpers.FMX.Delphi)
* [Zoomicon.Introspection.FMX.Delphi](https://github.com/Zoomicon/Zoomicon.Introspection.FMX.Delphi) (also wraps [Object-Debugger-For-Firemonkey](https://github.com/Birbilis/Object-Debugger-for-Firemonkey))
* [Zoomicon.Manipulation.FMX.Delphi](https://github.com/Zoomicon/Zoomicon.Manipulation.FMX.Delphi)
* [Zoomicon.Media.FMX.Delphi](https://github.com/Zoomicon/Zoomicon.Media.FMX.Delphi)
* [Zoomicon.ZUI.FMX.Delphi](https://github.com/Zoomicon/Zoomicon.ZUI.FMX.Delphi)
* [READCOM.Core](https://github.com/Zoomicon/READCOM.Core)

see [boss.json](https://github.com/Zoomicon/READCOM_App/blob/master/boss.json)

Notes:
* at Build/Compiler/Search path/All configurations - All platforms, using relative search paths to respective Boss cache folders (see App/modules folder)
* will need to manually install the BOSS packages (see modules subfolder that it creates) if BOSS doesn't install them as design packages

## Subrepositories
at 3rdPartyLib folder there are some Git subrepositories that you may also need to pull in. If you use a client like TortoiseGit, then right click each of those folders and do a Sync/Pull

## Build
open the READCOM.groupproj and right-click / build the project

## Open Views in Delphi IDE form designer
in the project group, right-click and install these packages first
* Zoomicon.Zooming
* Zoomicon.Introspection
* Zoomicon.Manipulation
* Zoomicon.Text
