# Changelog


## [6.1.7-2](https://github.com/eea/clms-backend/releases/tag/6.1.7-2) - 2026-12-23T01:28:38Z

### Internal

- ci(betterleaks): use the shared EEA action and add a weekly history audit - [valentinab25 -  [`bc43fdf`](https://github.com/eea/clms-backend/commit/bc43fdfdea7d9e29551646cec05c237c4cf0e987)]

## [6.1.6-3](https://github.com/eea/clms-backend/releases/tag/6.1.6-3) - 2026-12-15T14:33:08Z

### Internal

- ci(jenkins): build, test and push clms-backend image to Docker Hub from Jenkins

On master push eeacms/clms-backend:latest, on tag builds push the git tag,
only after the tests pass. - [valentinab25 -  [`6734631`](https://github.com/eea/clms-backend/commit/6734631cd4fd60f463053655d9f639d8bd75fbfb)]

## [6.0.15-164](https://github.com/eea/clms-backend/releases/tag/6.0.15-164) - 2026-08-11T23:26:38Z

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 18.1 ~ 18.2

* Change: Develop
  [ana-oprea]


## [6.0.15-163](https://github.com/eea/clms-backend/releases/tag/6.0.15-163) - 2026-08-10T23:37:46Z

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 18.0 ~ 18.1

* Change: Develop [GhitaB]


## [6.0.15-161](https://github.com/eea/clms-backend/releases/tag/6.0.15-161) - 2026-07-22T23:28:10Z

### Internal

- test: increase retrys on tests - [valentinab25 -  [`e9005bd`](https://github.com/eea/clms-backend/commit/e9005bd6b012dcc6c8d2704eb5a3e19a0731545e)]
- test: increase retrys on tests - [valentinab25 -  [`4c24e1b`](https://github.com/eea/clms-backend/commit/4c24e1b6c56cc6bcd9db41f93106f0a33f79cbb6)]

## [6.0.15-155](https://github.com/eea/clms-backend/releases/tag/6.0.15-155) - 2026-05-22T00:16:02Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.4 ~ 12.6

* Fix: Restore Plone 5.2 / Plone 6 compatibility for Scripts/Styles viewlets
  (try scripts/styles modules, fall back to resource)
  [valipod]

* Fix: Point Scripts/Styles viewlets to their split modules (.scripts/.styles)
  [valipod]

### Internal

- undo Release eea.volto.policy 12.5 - [Ghiță Bizău -  [`ebbfaa1`](https://github.com/eea/clms-backend/commit/ebbfaa1bdde8ad4ab65ea29f732e87f459982b0e)]

## [6.0.15-149](https://github.com/eea/clms-backend/releases/tag/6.0.15-149) - 2026-04-29T15:26:53Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.3 ~ 12.4

* Change: Cleanup printf - TeaserBlockSerializerBase._process_data called
  [avoinea]


## [6.0.15-148](https://github.com/eea/clms-backend/releases/tag/6.0.15-148) - 2026-04-22T00:22:27Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.2 ~ 12.3

* Change: Rename header settings control panel and add @layout-blocks-duplicates endpoint
  [razvanMiu]


## [6.0.15-144](https://github.com/eea/clms-backend/releases/tag/6.0.15-144) - 2026-04-17T00:27:29Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.0 ~ 12.1

* Change: Change header defaults
  [razvanMiu]


## [6.0.15-143](https://github.com/eea/clms-backend/releases/tag/6.0.15-143) - 2026-04-16T00:30:56Z

### Dependency updates

##### [clms.types](https://github.com/eea/clms.types/releases): 19.7 ~ 19.8

* Change: Develop
  [ana-oprea]


## [6.0.15-142](https://github.com/eea/clms-backend/releases/tag/6.0.15-142) - 2026-04-15T00:33:35Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.4 ~ 12.0




## [6.0.15-138](https://github.com/eea/clms-backend/releases/tag/6.0.15-138) - 2026-03-26T01:34:42Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]


## [6.0.15-131](https://github.com/eea/clms-backend/releases/tag/6.0.15-131) - 2026-03-05T01:25:23Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]


## [6.0.15-118](https://github.com/eea/clms-backend/releases/tag/6.0.15-118) - 2026-01-16T00:19:20Z

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 16.9 ~ 17.0

* Change: Develop
  [GhitaB]

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 15.7 ~ 15.8


## [6.0.15-116](https://github.com/eea/clms-backend/releases/tag/6.0.15-116) - 2025-12-23T00:57:33Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
  [avoinea - refs #295495]


## [6.0.15-115](https://github.com/eea/clms-backend/releases/tag/6.0.15-115) - 2025-12-22T10:18:20Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
  [avoinea - refs #295495]

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
  [razvanMiu - refs #295495]


## [6.0.15-110](https://github.com/eea/clms-backend/releases/tag/6.0.15-110) - 2025-12-04T18:55:48Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0


## [6.0.15-106](https://github.com/eea/clms-backend/releases/tag/6.0.15-106) - 2025-12-03T00:21:20Z

### Dependency updates

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 14.9 ~ 15.1


## [6.0.15-103](https://github.com/eea/clms-backend/releases/tag/6.0.15-103) - 2025-11-27T00:20:07Z

### Dependency updates

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 14.7 ~ 14.8


## [6.0.15-100](https://github.com/eea/clms-backend/releases/tag/6.0.15-100) - 2025-11-26T00:18:59Z

### Dependency updates

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 14.4 ~ 14.5


## [6.0.15-94](https://github.com/eea/clms-backend/releases/tag/6.0.15-94) - 2025-11-19T16:17:34Z

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
  [ichim-david refs #254622]


## [6.0.15-91](https://github.com/eea/clms-backend/releases/tag/6.0.15-91) - 2025-11-17T13:24:04Z

### Dependency updates

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 13.9 ~ 14.0


## [6.0.15-81](https://github.com/eea/clms-backend/releases/tag/6.0.15-81) - 2025-10-25T00:13:10Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-20 ~ 6.0.15-21 

##### eeacms/plone-backend:[6.0.15-21](https://github.com/eea/plone-backend/releases/tag/6.0.15-21)
###### Dependency updates

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.1 ~ 8.2

* Change: Fix: use plone.volto:default profile instead of default-homepage
 [nileshgulia1]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.0 ~ 9.1

* Fix: tests for Plone 5
 [ichim-david - refs #292589]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.0 ~ 9.1

* Fix: tests for Plone 5
  [ichim-david - refs #292589]


## [6.0.15-80](https://github.com/eea/clms-backend/releases/tag/6.0.15-80) - 2025-10-24T00:03:18Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-19 ~ 6.0.15-20 

##### eeacms/plone-backend:[6.0.15-20](https://github.com/eea/plone-backend/releases/tag/6.0.15-20)
###### Internal

- fix: security CVE vulnerability on lib2xml - [nileshgulia1 - [`f7b734c`](https://github.com/eea/plone-backend/commit/f7b734c11b574ee0018c26864e4ce5e44001eb89)]


## [6.0.15-72](https://github.com/eea/clms-backend/releases/tag/6.0.15-72) - 2025-10-13T23:16:01Z

### Dependency updates

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 13.0 ~ 13.1


## [6.0.15-69](https://github.com/eea/clms-backend/releases/tag/6.0.15-69) - 2025-10-10T23:16:17Z

### Dependency updates

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 12.8 ~ 12.9


## [6.0.15-68](https://github.com/eea/clms-backend/releases/tag/6.0.15-68) - 2025-10-08T17:13:05Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-18 ~ 6.0.15-19 

##### eeacms/plone-backend:[6.0.15-19](https://github.com/eea/plone-backend/releases/tag/6.0.15-19)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.4 ~ 9.0

* Fix: teaser block serializer to not clear href for non-http urls
 [ichim-david - refs #292589]
* Breaking: drop testing for Plone 5 that used plone.restapi 8.x
 Version 8 was deprecated in 2023
 [ichim-david - refs #292589]

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 15.1 ~ 15.2

* Change: Develop
  [GhitaB]

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 12.7 ~ 12.8

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.4 ~ 9.0

* Fix: teaser block serializer to not clear href for non-http urls
  [ichim-david - refs #292589]
* Breaking: drop testing for Plone 5 that used plone.restapi 8.x
  Version 8 was deprecated in 2023
  [ichim-david - refs #292589]


## [6.0.15-63](https://github.com/eea/clms-backend/releases/tag/6.0.15-63) - 2025-09-29T23:19:50Z

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 14.9 ~ 15.0

* Change: Develop
  [GhitaB]


## [6.0.15-60](https://github.com/eea/clms-backend/releases/tag/6.0.15-60) - 2025-09-26T23:17:07Z

### Dependency updates

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 12.2 ~ 12.3


## [6.0.15-43](https://github.com/eea/clms-backend/releases/tag/6.0.15-43) - 2025-08-29T23:16:04Z

### Dependency updates

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 11.2 ~ 11.3

##### [clms.types](https://github.com/eea/clms.types/releases): 18.2 ~ 18.3

* Change: Develop
  [GhitaB]


## [6.0.15-40](https://github.com/eea/clms-backend/releases/tag/6.0.15-40) - 2025-08-27T14:30:20Z

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 14.3 ~ 14.4

* Change: Develop
  [GhitaB]


## [6.0.15-37](https://github.com/eea/clms-backend/releases/tag/6.0.15-37) - 2025-08-21T23:15:27Z

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 14.0 ~ 14.1

* Change: Develop
  [GhitaB]

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 10.8 ~ 10.9


## [6.0.15-36](https://github.com/eea/clms-backend/releases/tag/6.0.15-36) - 2025-08-20T23:50:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-17 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
  [avoinea]


## [6.0.15-35](https://github.com/eea/clms-backend/releases/tag/6.0.15-35) - 2025-08-20T16:22:36Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-17 

##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
  [dobri1408]


## [6.0.15-29](https://github.com/eea/clms-backend/releases/tag/6.0.15-29) - 2025-08-14T23:14:19Z

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 13.7 ~ 13.8

* Change: Develop
  [GhitaB]


## [6.0.15-27](https://github.com/eea/clms-backend/releases/tag/6.0.15-27) - 2025-08-12T23:14:47Z

### Dependency updates

##### [clms.downloadtool](https://pypi.org/project/clms.downloadtool/#changelog): 10.1 ~ 10.2


## [6.0.15-26](https://github.com/eea/clms-backend/releases/tag/6.0.15-26) - 2025-08-11T23:43:36Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-15 ~ 6.0.15-16 

##### eeacms/plone-backend:[6.0.15-16](https://github.com/eea/plone-backend/releases/tag/6.0.15-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.1 ~ 8.2

* Change: Release with an older python 3 version
 [valentinab25]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.1 ~ 8.2

* Change: Release with an older python 3 version
  [valentinab25]


## [6.0.15-22](https://github.com/eea/clms-backend/releases/tag/6.0.15-22) - 2025-08-05T23:47:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-14 ~ 6.0.15-15 

##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]


## [6.0.15-21](https://github.com/eea/clms-backend/releases/tag/6.0.15-21) - 2025-08-05T08:59:33Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-13 ~ 6.0.15-14 

##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
  [ichim-david]


## [6.0.15-20](https://github.com/eea/clms-backend/releases/tag/6.0.15-20) - 2025-08-01T23:53:01Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-13 

##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
  [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
  to new attachedimage array of object like object_browser widget
  [ichim-david refs #254622]


## [6.0.15-19](https://github.com/eea/clms-backend/releases/tag/6.0.15-19) - 2025-07-23T23:42:59Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-11 ~ 6.0.15-12 

##### eeacms/plone-backend:[6.0.15-12](https://github.com/eea/plone-backend/releases/tag/6.0.15-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.4 ~ 1.5


## [6.0.15-18](https://github.com/eea/clms-backend/releases/tag/6.0.15-18) - 2025-07-03T23:15:12Z

### Internal

- chore: [JENKINS] remove ask.copernicus.eu - [valentinab25 -  [`8287fbb`](https://github.com/eea/clms-backend/commit/8287fbb09bca547ffecd3d1ddea2434a3f86e3a4)]

## [6.0.15-15](https://github.com/eea/clms-backend/releases/tag/6.0.15-15) - 2025-06-11T18:33:43Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-10 ~ 6.0.15-11 

##### eeacms/plone-backend:[6.0.15-11](https://github.com/eea/plone-backend/releases/tag/6.0.15-11)
###### Dependency updates

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.2 ~ 1.5


## [6.0.15-14](https://github.com/eea/clms-backend/releases/tag/6.0.15-14) - 2025-06-03T14:33:11Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-9 ~ 6.0.15-10 

##### eeacms/plone-backend:[6.0.15-10](https://github.com/eea/plone-backend/releases/tag/6.0.15-10)
###### Dependency updates

###### Downgrades 

###### [collective.regenv](https://pypi.org/project/collective.regenv/#changelog): 1.0.1dev2 ~ 1.0.0

###### New packages

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel): 1.1

###### Internal

- Release eea.api.controlpanel 1.1. Revert collective.regenv to 1.0.0 - [Alin Voinea - [`4c4ecdd`](https://github.com/eea/plone-backend/commit/4c4ecddf5d188f38267a97886d4b9004568bebf4)]


## [6.0.15-13](https://github.com/eea/clms-backend/releases/tag/6.0.15-13) - 2025-05-28T14:11:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-8 ~ 6.0.15-9 

##### eeacms/plone-backend:[6.0.15-9](https://github.com/eea/plone-backend/releases/tag/6.0.15-9)
###### Internal

- chore: [JENKINS] remove debug - [valentinab25 - [`120747d`](https://github.com/eea/plone-backend/commit/120747d888aafb924da8483e0e7d86b97bdd3802)]

### Internal

- wait for db startup - [silviupanaite -  [`17fc5c9`](https://github.com/eea/clms-backend/commit/17fc5c9289ab61112ea424fe0e32805a8e82aceb)]
- switch to pg_isready - [silviupanaite -  [`b60d7bc`](https://github.com/eea/clms-backend/commit/b60d7bc091643ccd80aee4c8bcc8f4b4a456121b)]

## [6.0.15-12](https://github.com/eea/clms-backend/releases/tag/6.0.15-12) - 2025-05-21T13:59:17Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-7 ~ 6.0.15-8 

##### eeacms/plone-backend:[6.0.15-8](https://github.com/eea/plone-backend/releases/tag/6.0.15-8)
###### Dependency updates

###### [collective.regenv](https://pypi.org/project/collective.regenv/#changelog): 1.0.0 ~ 1.0.1dev2

###### Internal

- Release collective.regenv 1.0.1dev2 - [Alin Voinea - [`32572dd`](https://github.com/eea/plone-backend/commit/32572dd4a4f259dcbefc0159f73ddc19232fd755)]


## [6.0.15-10](https://github.com/eea/clms-backend/releases/tag/6.0.15-10) - 2025-05-06T23:16:51Z

### Internal

- chore: [JENKINS] add ask url for webscore/sonarqube - [valentinab25 -  [`d0cbd8f`](https://github.com/eea/clms-backend/commit/d0cbd8f9fc5d96dd2201450274779932313c6594)]

## [6.0.15-9](https://github.com/eea/clms-backend/releases/tag/6.0.15-9) - 2025-04-30T23:55:50Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-6 ~ 6.0.15-7 

##### eeacms/plone-backend:[6.0.15-7](https://github.com/eea/plone-backend/releases/tag/6.0.15-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.1 ~ 5.3

* Bug fix: Fix creators_fullname and contributors_fullname metadata
 [avoinea - refs #284007]

* Feature: Expose creators_fullname and contributors_fullname as read-only metadata
 [tedw87 - refs #284007]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.1 ~ 7.2

* Feature: Add email field to Users vocabulary
 [tedw87 - refs #274362]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.1 ~ 7.2

* Feature: Add email field to Users vocabulary
  [tedw87 - refs #274362]


## [6.0.15-8](https://github.com/eea/clms-backend/releases/tag/6.0.15-8) - 2025-04-28T16:21:37Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-4 ~ 6.0.15-6 

##### eeacms/plone-backend:[6.0.15-6](https://github.com/eea/plone-backend/releases/tag/6.0.15-6)
###### Internal

- Update release_arm64.yml - [Eduard Fironda - [`3d9a41f`](https://github.com/eea/plone-backend/commit/3d9a41fb0bcb6d10528b0b3f3a6d967544ab5214)]
##### eeacms/plone-backend:[6.0.15-5](https://github.com/eea/plone-backend/releases/tag/6.0.15-5)
###### Internal

- Release plone.restapi 9.13.5 - refs #287071 - [Alin Voinea - [`8f7b0c9`](https://github.com/eea/plone-backend/commit/8f7b0c9331c1a792cd248c8fd940b7f654909d44)]


## [6.0.15-7](https://github.com/eea/clms-backend/releases/tag/6.0.15-7) - 2025-04-25T14:24:20Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-3 ~ 6.0.15-4 

##### eeacms/plone-backend:[6.0.15-4](https://github.com/eea/plone-backend/releases/tag/6.0.15-4)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.3 ~ 1.4


## [6.0.15-3](https://github.com/eea/clms-backend/releases/tag/6.0.15-3) - 2025-04-13T23:53:55Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-2 ~ 6.0.15-3 

##### eeacms/plone-backend:[6.0.15-3](https://github.com/eea/plone-backend/releases/tag/6.0.15-3)
###### Dependency updates

###### New packages

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3

###### Internal

- Release pas.plugins.authomatic 2.0.0rc3 - [alin - [`6c9e42b`](https://github.com/eea/plone-backend/commit/6c9e42b009bbf8cf008030023dbeee56ff9e1ebe)]


## [6.0.15-2](https://github.com/eea/clms-backend/releases/tag/6.0.15-2) - 2025-04-11T17:04:36Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-1 ~ 6.0.15-2 

##### eeacms/plone-backend:[6.0.15-2](https://github.com/eea/plone-backend/releases/tag/6.0.15-2)
###### Dependency updates

###### Removed packages

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc2

###### Internal

- fix: TypeError: argument of type 'bool' is not iterable - refs #286733 - [Alin Voinea - [`0909018`](https://github.com/eea/plone-backend/commit/09090185584cff84b646564b5913d8608e0716f9)]


## [6.0.15-1](https://github.com/eea/clms-backend/releases/tag/6.0.15-1) - 2025-04-09T16:16:15Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.14-1 ~ 6.0.15-1 

##### eeacms/plone-backend:[6.0.15-1](https://github.com/eea/plone-backend/releases/tag/6.0.15-1)
###### Plone

###### Upgrade 6.0.14 ~ 6.0.15 

* Plone [6.0.15](https://plone.org/download/releases/6.0.15)
* Plone [6.0.15rc2](https://plone.org/download/releases/6.0.15rc2)
* Plone [6.0.15rc1](https://plone.org/download/releases/6.0.15rc1)

###### Dependency updates

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 1.4.0 ~ 2.0.0rc2

###### Internal

- Release Plone 6.0.15 - [Alin Voinea - [`f94d45e`](https://github.com/eea/plone-backend/commit/f94d45e833b9c204eb8654429dc0177ef9029584)]


## [6.0.14-1](https://github.com/eea/clms-backend/releases/tag/6.0.14-1) - 2025-04-09T13:52:11Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.13-20 ~ 6.0.14-1 

##### eeacms/plone-backend:[6.0.14-1](https://github.com/eea/plone-backend/releases/tag/6.0.14-1)
###### Plone

###### Upgrade 6.0.13 ~ 6.0.14 

* Plone [6.0.14](https://plone.org/download/releases/6.0.14)

###### Dependency updates

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.1 ~ 6.0.2

###### [elastic-transport](https://pypi.org/project/elastic-transport/#changelog): 8.15.0 ~ 8.17.1

###### [elasticsearch](https://pypi.org/project/elasticsearch/#changelog): 8.15.1 ~ 8.17.2

###### [eventlet](https://pypi.org/project/eventlet/#changelog): 0.37.0 ~ 0.39.1

###### [pyasn1-modules](https://pypi.org/project/pyasn1-modules/#changelog): 0.4.1 ~ 0.4.2

###### Internal

- Build and Push ARM Docker Image with GitHub Actions - [Eddie - [`b702fe9`](https://github.com/eea/plone-backend/commit/b702fe94ebc1a8371fc7f5bd045346987eaba225)]
- fix indentation - [Eddie - [`7d0f8ba`](https://github.com/eea/plone-backend/commit/7d0f8ba34a85f5b66c460c8148ad7158d9296c83)]
- Release plone-backend 6.0.14 - [Alin Voinea - [`f4fcf2f`](https://github.com/eea/plone-backend/commit/f4fcf2fc6d6495508c6bc7a8c9d2d3c8295fff70)]


## [6.0.13-14](https://github.com/eea/clms-backend/releases/tag/6.0.13-14) - 2025-04-01T23:56:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.13-19 ~ 6.0.13-20 

##### eeacms/plone-backend:[6.0.13-20](https://github.com/eea/plone-backend/releases/tag/6.0.13-20)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.0 ~ 7.1

* Change: Make upgrade step for svg update more efficent - refs #276995
 [avoinea]


## [6.0.13-5](https://github.com/eea/clms-backend/releases/tag/6.0.13-5) - 2025-03-15T00:21:29Z

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 12.8 ~ 12.9

* Change: Develop
  [GhitaB]


## [6.0.13-4](https://github.com/eea/clms-backend/releases/tag/6.0.13-4) - 2025-03-13T01:01:15Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.13-16 ~ 6.0.13-19 

##### eeacms/plone-backend:[6.0.13-19](https://github.com/eea/plone-backend/releases/tag/6.0.13-19)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.2 ~ 1.3
##### eeacms/plone-backend:[6.0.13-18](https://github.com/eea/plone-backend/releases/tag/6.0.13-18)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.1 ~ 1.2
##### eeacms/plone-backend:[6.0.13-17](https://github.com/eea/plone-backend/releases/tag/6.0.13-17)
###### Dependency updates

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 1.2.1.dev3 ~ 1.4.0

###### New packages

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.1

###### Internal

- feat: added pas.plugins.eea - refs #281898 - [Alexandru Ghica - [`25b08d2`](https://github.com/eea/plone-backend/commit/25b08d232d01243e1b8f20eb46e3dd427083cb8d)]


## [6.0.13-3](https://github.com/eea/clms-backend/releases/tag/6.0.13-3) - 2025-03-07T00:22:20Z

### Dependency updates

##### [clms.addon](https://github.com/eea/clms.addon/releases): 12.7 ~ 12.8

* Change: Refs #278140 - CMS Content Export
  [GhitaB]


## [6.0.13-2](https://github.com/eea/clms-backend/releases/tag/6.0.13-2) - 2025-03-03T16:11:59Z


## [6.0.13-1](https://github.com/eea/clms-backend/releases/tag/6.0.13-1) - 2025-03-03T15:35:22Z

### Internal

- test: use default plone message - [valentinab25 -  [`d2a6975`](https://github.com/eea/clms-backend/commit/d2a6975029a0fd79f3d6ff60145511349b846896)]
- test: update default site check - [valentinab25 -  [`3cab8c0`](https://github.com/eea/clms-backend/commit/3cab8c02999426a14c7014d5029d15c560f295f1)]
