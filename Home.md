## Release Engineering

### Tags

* *pica-23* The distribution
* *pica-23-image* Has the packages for images
* *pica-23* The distribution with .fc23_1 dist tag, for rebuilds
* *pica-23-pidora* Inherits from Pidora. Not used anymore

### Targets

* *pica-23* Build
* *pica-23_1* Rebuilds

### Spinning the images

    koji -c ~/base-koji/koji.conf spin-appliance --nowait --ksurl 'git+https://github.com/pignus-project/pignus-kickstarts?#master' 'Pignus' 23 pica-23-image armv6hl pignus-minimal.ks
    koji -c ~/base-koji/koji.conf spin-appliance --nowait --ksurl 'git+https://github.com/pignus-project/pignus-kickstarts?#master' 'Pignus-Zero' 23 pica-23-image armv6hl pignus-zero.ks

## Build Farm

Hosted in [Brno Hackerspace](https://base48.cz/) premises.

Currently it's 4 x Banana Pi M3, 3 x IFC 6410 Dragonboard, a Novena Laptop, a CubieBoard, a Pandaboard, a BeagleBone Black and one Raspberry Pi 2: http://koji.base48.cz/koji/hosts

## Setting up build system for a new version

    pignus-koji add-tag f24 --parent=f23  --arches=armv6hl
    pignus-koji add-target f24-candidate f24 f24
    pignus-koji add-target f24 f24 f24