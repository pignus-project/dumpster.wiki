## Release Engineering

### Tags

* *f24* The distribution, version 24
* *f24-image* Has the packages for version 24 images
* *f23* The distribution, version 23
* *f23-image* Has the packages for version 23 images
* *f23_1* The distribution with .fc23_1 dist tag, for rebuilds
* *f23-pidora* Inherits from Pidora. Not used anymore

### Targets

* *f24* Version 24 builds
* *f23* Version 23 builds
* *f23_1* Version 23 rebuilds

### Spinning the images

    koji -c ~/base-koji/koji.conf spin-appliance --nowait --ksurl 'git+https://github.com/pignus-project/pignus-kickstarts?#master' 'Pignus' 23 pica-23-image armv6hl pignus-minimal.ks
    koji -c ~/base-koji/koji.conf spin-appliance --nowait --ksurl 'git+https://github.com/pignus-project/pignus-kickstarts?#master' 'Pignus-Zero' 23 pica-23-image armv6hl pignus-zero.ks

## Build Farm

Hosted in [Brno Hackerspace](https://base48.cz/) premises.

Currently it's 4 x Banana Pi M3, 3 x IFC 6410 Dragonboard, a Novena Laptop, a CubieBoard, a Pandaboard, a BeagleBone Black and one Raspberry Pi 2: http://koji.base48.cz/koji/hosts

## Building a new version

### Set up build system

    pignus-koji add-tag f24 --parent=f23  --arches=armv6hl
    pignus-koji add-target f24-candidate f24 f24
    pignus-koji add-target f24 f24 f24
    pignus-koji add-tag f24-image --parent=f23  --arches=armv6hl
    pignus-koji add-tag-inheritance --priority=10 --noconfig f24-image f23-image
    pignus-koji regen-repo f24

    pignus-koji remove-tag-inheritance rawhide f23
    pignus-koji add-tag-inheritance rawhide f24
    pignus-koji remove-tag-inheritance rawhide-image f23
    pignus-koji add-tag-inheritance rawhide-image f24
    pignus-koji remove-tag-inheritance rawhide-image f23-image
    pignus-koji add-tag-inheritance --priority=10 --noconfig rawhide-image f24-image


### Update some essential tooling

 * Update and build pignus-repos
 * Update and build pignus-release, adding mash configuration for the new release

### Sync the groups

Requires some manual checking, blocking obsolete packages:

    koji show-groups --comps f25 >f25.xml
    sed 's/fedora-release/pignus-release/g;s/fedora-logos/generic-logos/g' -i f25.xml
    pignus-koji import-comps f25.xml f25
    pignus-koji show-groups --comps f25 >pignus-f25.xml
    diff f25.xml pignus-f25.xml

Also the upstream comps.xml needs to be synced with the -image tag's groups. Somehow.

### Install the new mash configuration and enable composes

    scp pignus-release/pignus-*.base48.mash root@koji.base48.cz:/etc/mash/
    ssh root@koji.base48.cz systemctl enable compose-pignus@24.timer
    ssh root@koji.base48.cz systemctl start compose-pignus@24.timer
