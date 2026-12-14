# Third-Party Software Notices

JamTaba incorporates or depends on third-party software components. These components remain subject to their respective licenses and copyright notices.

The MIT license in the repository root applies only to original JamTaba code for which the project maintainer has the right to grant that license. Third-party components are not relicensed under the JamTaba MIT License.

## Components identified in the repository

| Component | Location / Distribution | License |
|---|---|---|
| SingleApplication | `src/Libs/SingleApplication/` | MIT. Original LICENSE file retained. |
| RtMidi | `src/Libs/RtMidi/` | Permissive license included in source files. Original copyright and license notices must be retained. |
| QtWinMigrate | `PROJECTS/qtwinmigrate/` | Qt-licensed third-party code. Subject to its original Qt license terms and notices. |
| Qt | External dependency | Subject to the applicable Qt license terms and version. |
| VST SDK | Downloaded separately | Subject to Steinberg's applicable SDK license terms. |
| PortAudio | External dependency | License identification pending verification. |
| minimp3 | External dependency | License identification pending verification. |
| libvorbis | External dependency | License identification pending verification. |
| libogg | External dependency | License identification pending verification. |

## Build and dependency notes

QtWinMigrate is retained in the repository because it is required by the existing Windows build configuration. Its original licensing terms and notices must be preserved.

The VST SDK and certain precompiled dependencies are obtained separately and are not included in this repository.

## General notice

Third-party components remain subject to their original copyright notices, license texts, and applicable terms. The root MIT license does not replace or override those licenses.

This document is an inventory of identified third-party components and is not a substitute for their original license texts.

Additional third-party dependencies may be identified as the build configuration and dependency inventory are reviewed.
