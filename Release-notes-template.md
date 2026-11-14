# Release notes template

## General instructions

The following markdown can, and should be used as a template for new release' release notes.
Please, __DO NOT FORGET TO EDIT THE FOLLOWING PORTIONS:__

- Title and general notes (not present in template)
- New Functionality sections
- Bug fixes section
- Add any additional pertinent information or sections
- Replace `<x.y.z>` with the release version in the URLs below `<!-- these urls need updating each release -->`, and update the tweet text

## Unrendered, raw markdown template

Copy and paste this to get started on a [new draft release]:

[new draft release]: https://github.com/sourceryinstitute/OpenCoarrays/releases/new

```
<!-- generic, reusable header between releases -->

<div align="center">

[![Github Releases (by Asset)][downloads badge]][primary release asset] [![Build Status][tag build badge]][tag build link] [![license][license badge]][license link] [![Twitter URL][twitter badge]][do tweet]

</div>
New Functionality
-----------------

- add content here!

Bug Fixes
---------

- #1: Describe, in brief, the fixed issue
- Describe other fixes!

<!-- footer can be reused between releases -->

Installation
------------

Please see [the installation instructions] for more details on how to build and install this version of OpenCoarrays

---

<div align="center">

[![GitHub forks][forks badge]][do fork] [![GitHub stars][stars badge]][GH home] [![GitHub watchers][watchers badge]][GH home] [![Twitter URL][twitter badge]][do tweet]

</div>

<!-- these urls need updating each release -->

[primary release asset]: https://github.com/sourceryinstitute/OpenCoarrays/releases/download/<x.y.z>/OpenCoarrays-<x.y.z>.tar.gz
[downloads badge]: https://img.shields.io/github/downloads/sourceryinstitute/OpenCoarrays/<x.y.z>/OpenCoarrays-<x.y.z>.tar.gz.svg
[tag build badge]: https://github.com/sourceryinstitute/OpenCoarrays/actions/workflows/ci-ubuntu-26.04.yml/badge.svg?branch=<x.y.z>
[tag build link]: https://github.com/sourceryinstitute/OpenCoarrays/actions/workflows/ci-ubuntu-26.04.yml?query=branch%3A<x.y.z>
[license link]: https://github.com/sourceryinstitute/opencoarrays/blob/<x.y.z>/LICENSE
[do tweet]: https://twitter.com/intent/tweet?hashtags=HPC,Fortran,PGAS&related=wavebitsci,gnutools,DegenerateConic,HPCwire,HPC_Guru,hpcprogrammer,SciNetHPC&text=OpenCoarrays+2.7.0+released%21+with+full+support+for+GFortran+9.1,+improved+teams+support,+partial+support+for+DT+collectives+and+bug+fixes.&url=https%3A//github.com/sourceryinstitute/opencoarrays/releases/latest&via=zbeekman
[the installation instructions]: https://github.com/sourceryinstitute/opencoarrays/blob/<x.y.z>/INSTALL.md

<!-- these urls are static between releases -->

[license badge]: https://img.shields.io/badge/license-BSD%203--clause-blue.svg
[forks badge]: https://img.shields.io/github/forks/sourceryinstitute/opencoarrays.svg?style=social&label=Fork
[do fork]: https://github.com/sourceryinstitute/opencoarrays/fork
[stars badge]: https://img.shields.io/github/stars/sourceryinstitute/opencoarrays.svg?style=social&label=Star
[GH home]: https://github.com/sourceryinstitute/opencoarrays
[watchers badge]: https://img.shields.io/github/watchers/sourceryinstitute/opencoarrays.svg?style=social&label=Watch
[twitter badge]: https://img.shields.io/twitter/url/http/shields.io.svg?style=social
```

---

## Rendered markdown:

---

<!-- generic, reusable header between releases -->

<div align="center">

[![Github Releases (by Asset)][downloads badge]][primary release asset] [![Build Status][tag build badge]][tag build link] [![license][license badge]][license link] [![Twitter URL][twitter badge]][do tweet]

</div>

New Functionality
-----------------

- add content here!

Bug Fixes
---------

- #1: Describe, in brief, the fixed issue
- Describe other fixes!

<!-- footer can be reused between releases -->

Installation
------------

Please see [the installation instructions] for more details on how to build and install this version of OpenCoarrays

---

<div align="center">

[![GitHub forks][forks badge]][do fork] [![GitHub stars][stars badge]][GH home] [![GitHub watchers][watchers badge]][GH home] [![Twitter URL][twitter badge]][do tweet]

</div>

<!-- these urls need updating each release -->

[primary release asset]: https://github.com/sourceryinstitute/OpenCoarrays/releases/download/<x.y.z>/OpenCoarrays-<x.y.z>.tar.gz
[downloads badge]: https://img.shields.io/github/downloads/sourceryinstitute/OpenCoarrays/<x.y.z>/OpenCoarrays-<x.y.z>.tar.gz.svg
[tag build badge]: https://github.com/sourceryinstitute/OpenCoarrays/actions/workflows/ci-ubuntu-26.04.yml/badge.svg?branch=<x.y.z>
[tag build link]: https://github.com/sourceryinstitute/OpenCoarrays/actions/workflows/ci-ubuntu-26.04.yml?query=branch%3A<x.y.z>
[license link]: https://github.com/sourceryinstitute/opencoarrays/blob/<x.y.z>/LICENSE
[do tweet]: https://twitter.com/intent/tweet?hashtags=HPC,Fortran,PGAS&related=wavebitsci,gnutools,DegenerateConic,HPCwire,HPC_Guru,hpcprogrammer,SciNetHPC&text=OpenCoarrays+2.7.0+released%21+with+full+support+for+GFortran+9.1,+improved+teams+support,+partial+support+for+DT+collectives+and+bug+fixes.&url=https%3A//github.com/sourceryinstitute/opencoarrays/releases/latest&via=zbeekman
[the installation instructions]: https://github.com/sourceryinstitute/opencoarrays/blob/<x.y.z>/INSTALL.md

<!-- these urls are static between releases -->

[license badge]: https://img.shields.io/badge/license-BSD%203--clause-blue.svg
[forks badge]: https://img.shields.io/github/forks/sourceryinstitute/opencoarrays.svg?style=social&label=Fork
[do fork]: https://github.com/sourceryinstitute/opencoarrays/fork
[stars badge]: https://img.shields.io/github/stars/sourceryinstitute/opencoarrays.svg?style=social&label=Star
[GH home]: https://github.com/sourceryinstitute/opencoarrays
[watchers badge]: https://img.shields.io/github/watchers/sourceryinstitute/opencoarrays.svg?style=social&label=Watch
[twitter badge]: https://img.shields.io/twitter/url/http/shields.io.svg?style=social