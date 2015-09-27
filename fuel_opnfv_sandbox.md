# Fuel@OPNFV developers pipeline

## Brief project description
This is a lightweight CI-engine (build-/deploy-/verify- engine) for [Fuel@OPNFV](https://wiki.opnfv.org/get_started/fuel_status).
It requires an Ubuntu 14.04 server/desktop with at least 16 hyper-threads, 32 GByte of 
RAM and 1TB disk.

## Status
**We Are approaching the 1.0 release:**
* Stable/1.0 branch has been created - Only 1.0/Arno SR1 reported bugs gets cherry-picked to this branch after having been verified on master.
* 1.0 release is scheduled for Mid October (2-3 weeks after the OPNFV Arno SR1 release)

**Current status:**
* CI-Pipeline: Working
* OPNFV@Fuel master: Generally working (Test pipeline broken)
* OPNFV@Fuel stable/Arno: Working (Test pipeline broken)
* OPNFV@Fuel arno.2015.1.0: Working (Test pipeline broken)

## Howto
[Howto presentation](https://www.dropbox.com/s/d6rwdf6dmcablfw/Developer-pipeline.pdf?dl=0)

## Youtube demonstration
[Part 1](https://www.youtube.com/watch?v=ppnUiiRZNgQ&feature=youtube_gdata)

[Part 2](https://www.youtube.com/watch?v=hl2fjBu_JiA&feature=youtube_gdata)

[Part 3](https://www.youtube.com/watch?v=GOJyJSD6WIw&feature=youtube_gdata)

[Part 4](https://www.youtube.com/watch?v=-5vrZt-T6z4&feature=youtube_gdata)

[Part 5](https://www.youtube.com/watch?v=TwhaBdiG7Kg&feature=youtube_gdata)

[Part 6](https://www.youtube.com/watch?v=5zzUmroyLYE&feature=youtube_gdata)

[Part 7](https://www.youtube.com/watch?v=KUWukNkPFP4&feature=youtube_gdata)

## Project facts
**Project name:** Simple standalone OPNFV CI engine for Fuel and other OPNFV installers.

**git-repo:** github.com:jonasbjurel/OPNFV-Playground

**IRC:** - (No project meetings as of now - we still communicate through github issues and commits) 

**Project lead (email/github id):** jonasbjurel@hotmail.com/jonasbjurel

**Collaborators (email/github id):**

* jonasbjurel@hotmail.com/jonasbjurel
* stefan.k.berg@ericsson.com/consultron 
* szilard.cserey@ericsson.com/szilardcserey
* daniel.smith@ericsson.com/lmcdasm 
* jose.lausuch@ericsson.com/joselausuch
* fatih.degirmenci@ericsson.com/fdegir

**Project status:** Non official/non commercial/non sponsored

**Releases:** Not released
1.0 release is scheduled for Mid October 2015 (2-3 weeks after the OPNFV Arno SR1 release)

## Q&A
You will find the Q&A session [here](https://github.com/jonasbjurel/OPNFV-Playground/wiki/qa)

## Howto report issues, or express whiches:
You can report any issues you experience-, or whiches on what you wan to see next - [here](https://github.com/jonasbjurel/OPNFV-Playground/issues), but remember that this is a entirely un-sponsored open-source project, and the priorities are set by those who dedicate their spare time on this project, and if you can - why not contribute the fix your self?

## Howto contribute:
You'll find the procedures on how to contribute or how to become a collaborator in the [ONBOARDING.rst](https://github.com/jonasbjurel/OPNFV-Playground/blob/master/ci_fuel_opnfv/ONBOARDING.rst) file.
General github guidelines on contribution/fork/pull-request can be found here:
* [Fork manual](https://help.github.com/articles/fork-a-repo/)
* [Pull-request manual](https://help.github.com/articles/using-pull-requests/)

## Roadmap:
The roadmap will generally be synchronized with OPNFV release cadence (+/- 4 weeks).
* 1.0 release is scheduled for Mid October 2015 (2-3 weeks after the OPNFV Arno SR1 release)
* 1.1 Service release is scheduled for End November 2015 - And will support intermediate OPNFV project support for Fuel 7.0/OpenStack Kilo
* 1.2 Service release is scheduled for end Jan 2016 - And will support intermediate OPNFV project support for Fuel 7.1/OpenStack Kilo
* 2.0 Main release is scheduled for mid Mar 2016 - And will support OPNFV B-release for Fuel 8.0/OpenStack Liberty, also including a fully supported ci_pipeline dash-board.

An indication of near term road-map items/issues can be found [here](https://github.com/jonasbjurel/OPNFV-Playground/issues).

## Licence
Licence terms for this project/repository, but excluding any and all references from this project (in text, automated by programatic code, or otherwise) can be found in the [LICENCE.rst](https://github.com/jonasbjurel/OPNFV-Playground/blob/master/ci_fuel_opnfv/ONBOARDING.rst) file.