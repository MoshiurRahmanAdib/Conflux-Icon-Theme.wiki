Icons seem to not work as expected in KDE plasma and KDE apps. I am trying to fix them using workarounds, but for now I'd consider KDE to be unsupported (you can still try using it but a lot of things probably wouldn't look right). If anyone knows of a good solution, please let me know! Details below.

### Broken `<clipPath>`

> A [clipping path](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/clipPath) restricts the region to which paint can be applied. Conceptually, parts of the drawing that lie outside of the region bounded by the clipping path are not drawn.

(In Inkscape, this is done by selecting two objects, and doing "Set Clip" from the right-click menu.)

**Relevant links**
- This seems to be the bug: https://qt-project.atlassian.net/browse/QTBUG-118854
- https://bugs.kde.org/show_bug.cgi?id=516007
- https://doc.qt.io/qt-6/svgextensions.html says "\<clipPath\> is not supported"


For example, this is what these icons are supposed to look like:

![user-trash-full icon](https://github.com/MoshiurRahmanAdib/Conflux-Icon-Theme/blob/main/places/scalable/user-trash-full.svg)
![dolphin icon](https://github.com/MoshiurRahmanAdib/Conflux-Icon-Theme/blob/main/apps/scalable/dolphin.svg)

And this is what it looks like in KDE:

![Broken Clip Path](https://github.com/MoshiurRahmanAdib/Conflux-Icon-Theme/blob/main/images/kde-broken-clip.png)

### Broken Theme Inherits

https://specifications.freedesktop.org/icon-theme/
> If an icon name is not found in the current theme, it is searched for in the inherited theme (and recursively in all the inherited themes).

Names of icon themes can be added under `Inherits` in [`index.theme`](https://github.com/MoshiurRahmanAdib/Conflux-Icon-Theme/blob/main/index.theme). This should make it so that when an icon is not present in this theme, one from the next inherited theme is used. Except for some reason, in KDE, it chooses some other random icon when instead of looking in the inherited themes first. All these icons are being chosen from Conflux when I wanted them to have come from Breeze:

![Broken theme inherits](https://github.com/MoshiurRahmanAdib/Conflux-Icon-Theme/blob/main/images/kde-broken-inherits.png)

(the problem may be in [KIconThemes](https://github.com/KDE/kiconthemes). maybe something to do with `findMatchingIcon` [here](https://github.com/KDE/kiconthemes/blob/master/src/kiconloader.cpp)?)