# Changelog

## [0.17.3](https://github.com/neurobagel/neurobagel/compare/query-tool-v0.17.2...query-tool-v0.17.3) (2026-12-18)


### 🚀 Enhancements

* add holiday service notice to the query tool ([#105](https://github.com/neurobagel/neurobagel/issues/105)) ([@rmanaem](https://github.com/rmanaem)) ([3f87b30](https://github.com/neurobagel/neurobagel/commit/3f87b30c10750872fb23a32ba4f89dac2dee2d15))


### 🔩 Dependency Updates

* bump major version dependencies ([#65](https://github.com/neurobagel/neurobagel/issues/65)) ([@surchs](https://github.com/surchs)) ([2e16b7c](https://github.com/neurobagel/neurobagel/commit/2e16b7c467619558456e3c0ffee0627ababab4d9))
* remove unused Tailwind typography plugin ([#80](https://github.com/neurobagel/neurobagel/issues/80)) (@RajGahoi) ([db79eb0](https://github.com/neurobagel/neurobagel/commit/db79eb0ab670c892713de5a8b9a7654c1dc0dc6d))
* upgrade to Node.js 26 ([#78](https://github.com/neurobagel/neurobagel/issues/78)) (@RajGahoi) ([2b4a108](https://github.com/neurobagel/neurobagel/commit/2b4a1081a5e0808af4f781a5814ec791856aae39))

## v0.17.2 (Thu Nov 26 2026)

#### 🚀 Enhancements

- Trigger release [#917](https://github.com/neurobagel/query-tool/pull/917) ([@rmanaem](https://github.com/rmanaem))

#### 🐛 Bug Fixes

- [FIX] Display skeleton loading state while imaging modality metadata is loading [#894](https://github.com/neurobagel/query-tool/pull/894) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 1

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

---

## v0.17.1 (Fri Oct 23 2026)

#### 🚀 Enhancements

- [ENH] Rename "Neurobagel graph" to "Neurobagel node" and add explanatory tooltip [#893](https://github.com/neurobagel/query-tool/pull/893) ([@Copilot](https://github.com/Copilot))

#### 🏠 Internal

- [TST] fix flakiness in form node selection test [#878](https://github.com/neurobagel/query-tool/pull/878) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Display diff for example files on pull request [#872](https://github.com/neurobagel/query-tool/pull/872) ([@rmanaem](https://github.com/rmanaem) [@alyssadai](https://github.com/alyssadai))
- [MNT] Add OpenSSF Scorecard badge to README [#875](https://github.com/neurobagel/query-tool/pull/875) ([@alyssadai](https://github.com/alyssadai))
- [MNT] Address Security and Quality Issues [#870](https://github.com/neurobagel/query-tool/pull/870) ([@rmanaem](https://github.com/rmanaem))
- [MNT] Add missing attribute options to mocked responses - #855 [#855](https://github.com/neurobagel/query-tool/pull/855) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 3

- [@Copilot](https://github.com/Copilot)
- Alyssa Dai ([@alyssadai](https://github.com/alyssadai))
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

---

## v0.17.0 (Tue Sep 15 2026)

#### 💥 Breaking Changes

- [ENH] Enable selecting multiple options for AND queries [#841](https://github.com/neurobagel/query-tool/pull/841) ([@rmanaem](https://github.com/rmanaem))

#### 🐛 Bug Fixes

- [FIX] Virtualize dataset card rendering in `ResultContainer` to resolve selection lag [#858](https://github.com/neurobagel/query-tool/pull/858) ([@rmanaem](https://github.com/rmanaem) [@surchs](https://github.com/surchs))

#### 🏠 Internal

- [TST] Intercept and wait for nodes and pipelines in `ResultsTSV` [#853](https://github.com/neurobagel/query-tool/pull/853) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 2

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.16.1 (Mon Aug 31 2026)

:tada: This release contains work from new contributors! :tada:

Thanks for all your work!

:heart: Sarthak Jagota ([@SarthakJagota](https://github.com/SarthakJagota))

:heart: Aravind ([@gmarav05](https://github.com/gmarav05))

#### 🚀 Enhancements

- [ENH] Fix dataset title to span full width in result card. [#738](https://github.com/neurobagel/query-tool/pull/738) ([@gmarav05](https://github.com/gmarav05) [@alyssadai](https://github.com/alyssadai) [@rmanaem](https://github.com/rmanaem))
- [REF] Refactor ImagingModalitiesColumn to use Stack with Divider [#745](https://github.com/neurobagel/query-tool/pull/745) ([@Tusharjamdade](https://github.com/Tusharjamdade) [@rmanaem](https://github.com/rmanaem))

#### 🐛 Bug Fixes

- [FIX] Only linkify HTTP references in dataset cards [#846](https://github.com/neurobagel/query-tool/pull/846) ([@Copilot](https://github.com/Copilot) [@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [REF] Refactor generateTSVString to use pure transformations and remove mutation - #748 [#748](https://github.com/neurobagel/query-tool/pull/748) ([@SarthakJagota](https://github.com/SarthakJagota))
- [MNT] Removed airbnb eslint config and moved to eslint 9 [#805](https://github.com/neurobagel/query-tool/pull/805) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 6

- [@Copilot](https://github.com/Copilot)
- Alyssa Dai ([@alyssadai](https://github.com/alyssadai))
- Aravind ([@gmarav05](https://github.com/gmarav05))
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sarthak Jagota ([@SarthakJagota](https://github.com/SarthakJagota))
- Tushar Jamdade ([@Tusharjamdade](https://github.com/Tusharjamdade))

---

## v0.16.0 (Tue May 26 2026)

#### 🚀 Enhancements

- [ENH] Implement visualization for catalog datasets [#794](https://github.com/neurobagel/query-tool/pull/794) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Make notifications drawer icon clearly indicate warnings [#736](https://github.com/neurobagel/query-tool/pull/736) ([@Tusharjamdade](https://github.com/Tusharjamdade))
- [ENH] Add tooltips to imaging modality buttons [#717](https://github.com/neurobagel/query-tool/pull/717) ([@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [MNT] Resolve flaky behaviour of the component test suite [#719](https://github.com/neurobagel/query-tool/pull/719) ([@rmanaem](https://github.com/rmanaem))
- [FIX] Correct the position of `ErrorBoundary` in the app to catch render errors [#714](https://github.com/neurobagel/query-tool/pull/714) ([@rmanaem](https://github.com/rmanaem))

#### 📝 Documentation

- [ENH] Update command and docstring [#752](https://github.com/neurobagel/query-tool/pull/752) ([@surchs](https://github.com/surchs))

#### Authors: 3

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))
- Tushar Jamdade ([@Tusharjamdade](https://github.com/Tusharjamdade))

---

## v0.15.1 (Tue Jan 20 2026)

#### 🐛 Bug Fixes

- [FIX] Fix overlapping imaging modality and derivative group buttons and improve ResultCard responsiveness [#711](https://github.com/neurobagel/query-tool/pull/711) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 1

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

---

## v0.15.0 (Thu Jan 15 2026)

#### 💥 Breaking Changes

- [ENH] Display enriched dataset level info on result cards [#697](https://github.com/neurobagel/query-tool/pull/697) ([@rmanaem](https://github.com/rmanaem))

#### 🚀 Enhancements

- [ENH] Add timestamp to downloaded result filenames [#681](https://github.com/neurobagel/query-tool/pull/681) ([@Tusharjamdade](https://github.com/Tusharjamdade) [@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [CI] Rename generated example files to remove timestamps [#701](https://github.com/neurobagel/query-tool/pull/701) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 2

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Tushar Jamdade ([@Tusharjamdade](https://github.com/Tusharjamdade))

---

## v0.14.0 (Thu Dec 11 2025)

#### 💥 Breaking Changes

- [ENH] Fetch imaging modality options from an API endpoint [#684](https://github.com/neurobagel/query-tool/pull/684) ([@rmanaem](https://github.com/rmanaem))

#### 🚀 Enhancements

- [ENH] Replace dropdown selector with radio button group [#683](https://github.com/neurobagel/query-tool/pull/683) ([@Tusharjamdade](https://github.com/Tusharjamdade) [@rmanaem](https://github.com/rmanaem))

#### Authors: 2

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Tushar Jamdade ([@Tusharjamdade](https://github.com/Tusharjamdade))

---

## v0.13.3 (Tue Nov 25 2025)

#### 🏠 Internal

- [ENH] Make node admonitions configurable [#671](https://github.com/neurobagel/query-tool/pull/671) ([@surchs](https://github.com/surchs))

#### Authors: 1

- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.13.2 (Wed Nov 12 2025)

#### 🚀 Enhancements

- [MNT] Switch to using Apptainer command in "How to get data" instructions [#666](https://github.com/neurobagel/query-tool/pull/666) ([@alyssadai](https://github.com/alyssadai))

#### Authors: 1

- Alyssa Dai ([@alyssadai](https://github.com/alyssadai))

---

## v0.13.1 (Sun Nov 09 2025)

#### 🏠 Internal

- Bump version from 0.12.1 to 0.13.0 [#663](https://github.com/neurobagel/query-tool/pull/663) ([@surchs](https://github.com/surchs))
- [FIX] Remove git-tag from release wf [#662](https://github.com/neurobagel/query-tool/pull/662) ([@surchs](https://github.com/surchs))

#### Authors: 1

- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.13.1 (Sat Nov 08 2025)

#### 🏠 Internal

- [FIX] Remove git-tag from release wf [#662](https://github.com/neurobagel/query-tool/pull/662) ([@surchs](https://github.com/surchs))

#### Authors: 1

- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.13.0 (Mon Nov 03 2025)

#### 🚀 Enhancements

- [ENH] Split query into dataset- and subject-level query [#651](https://github.com/neurobagel/query-tool/pull/651) ([@rmanaem](https://github.com/rmanaem))
- [FIX] race condition between git-tag and npm version [#659](https://github.com/neurobagel/query-tool/pull/659) ([@surchs](https://github.com/surchs))

#### 🏠 Internal

- [FIX] Manually bumped `package.json` version [#657](https://github.com/neurobagel/query-tool/pull/657) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Add npm plugin to auto [#656](https://github.com/neurobagel/query-tool/pull/656) ([@surchs](https://github.com/surchs))

#### Authors: 2

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.12.0 (Thu Oct 16 2025)

#### 🚀 Enhancements

- [ENH] Add newly supported imaging types [#637](https://github.com/neurobagel/query-tool/pull/637) ([@surchs](https://github.com/surchs))

#### 🐛 Bug Fixes

- [FIX] Handle unknown imageing modalities gracefully [#644](https://github.com/neurobagel/query-tool/pull/644) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 2

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.11.1 (Thu Sep 18 2025)

#### 🚀 Enhancements

- [FIX] Fixed the `Cannot select "All"` bug [#628](https://github.com/neurobagel/query-tool/pull/628) ([@rmanaem](https://github.com/rmanaem))
- [MNT] Removed Healthy control checkbox [#618](https://github.com/neurobagel/query-tool/pull/618) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 1

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

---

## v0.11.0 (Wed Aug 06 2025)

#### 🚀 Enhancements

- [ENH] Add error alert component to display errors [#592](https://github.com/neurobagel/query-tool/pull/592) ([@surchs](https://github.com/surchs))

#### 🐛 Bug Fixes

- [FIX] Added link to docs on the error boundary [#546](https://github.com/neurobagel/query-tool/pull/546) ([@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [MNT] Ensure typescript checks run before commit [#600](https://github.com/neurobagel/query-tool/pull/600) ([@surchs](https://github.com/surchs))
- [FIX] linting scripts for lintstaged [#591](https://github.com/neurobagel/query-tool/pull/591) ([@surchs](https://github.com/surchs))
- [FIX] Fixed the query result examples missing SNOMED labels bug [#557](https://github.com/neurobagel/query-tool/pull/557) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 2

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.10.1 (Tue Apr 01 2025)

#### 🏠 Internal

- [FIX] Update version in release deployments [#526](https://github.com/neurobagel/query-tool/pull/526) ([@surchs](https://github.com/surchs))

#### Authors: 1

- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.10.0 (Wed Mar 26 2025)

#### 💥 Breaking Changes

- [FIX] Stop appending trailing slash to f-API request [#484](https://github.com/neurobagel/query-tool/pull/484) ([@surchs](https://github.com/surchs))

#### 🚀 Enhancements

- [MNT] Changed `Flow Weighted` label and name to `Functional MRI` [#514](https://github.com/neurobagel/query-tool/pull/514) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Adjust form layout for small and tab screens [#476](https://github.com/neurobagel/query-tool/pull/476) ([@Tusharjamdade](https://github.com/Tusharjamdade) [@surchs](https://github.com/surchs))

#### 🐛 Bug Fixes

- [FIX] Prevent previously selected pipeline version from appearing in the query after the field has been disabled [#487](https://github.com/neurobagel/query-tool/pull/487) ([@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [REF] Revert to simple release workflow with post-release package.json bump [#523](https://github.com/neurobagel/query-tool/pull/523) ([@surchs](https://github.com/surchs))

#### 📝 Documentation

- [DOC] Document NB_QUERY_HEADER_SCRIPT [#468](https://github.com/neurobagel/query-tool/pull/468) ([@surchs](https://github.com/surchs))

#### Authors: 3

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))
- Tushar Jamdade ([@Tusharjamdade](https://github.com/Tusharjamdade))

---

## v0.9.3 (Thu Jan 30 2025)

#### 🏠 Internal

- [FIX] Custom script addition in header [#469](https://github.com/neurobagel/query-tool/pull/469) ([@surchs](https://github.com/surchs) [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot]))

#### Authors: 2

- [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot])
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.9.2 (Wed Jan 29 2025)

#### 🏠 Internal

- [FIX] Change internal port to 5173 [#467](https://github.com/neurobagel/query-tool/pull/467) ([@surchs](https://github.com/surchs))

#### Authors: 1

- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.9.1 (Wed Jan 29 2025)

#### 🏠 Internal

- [CI] Updated `deploy` workflow to checkout with submodules [#465](https://github.com/neurobagel/query-tool/pull/465) ([@rmanaem](https://github.com/rmanaem) [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot]))

#### Authors: 2

- [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot])
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

---

## v0.9.0 (Wed Jan 29 2025)

:tada: This release contains work from a new contributor! :tada:

Thank you, Tushar Jamdade ([@Tusharjamdade](https://github.com/Tusharjamdade)), for all your work!

#### 🚀 Enhancements

- [ENH] Add singularity command switcher [#442](https://github.com/neurobagel/query-tool/pull/442) ([@surchs](https://github.com/surchs) [@rmanaem](https://github.com/rmanaem))
- [ENH] making dataset hyperlinks more recognizable [#457](https://github.com/neurobagel/query-tool/pull/457) ([@Tusharjamdade](https://github.com/Tusharjamdade))
- [ENH] Implement Notification Icon with Badge for Warnings and Its Test [#432](https://github.com/neurobagel/query-tool/pull/432) ([@Tusharjamdade](https://github.com/Tusharjamdade) [@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [CI] Release the query tool [#462](https://github.com/neurobagel/query-tool/pull/462) ([@alyssadai](https://github.com/alyssadai))
- [CI] Updated `update_examples workflow` to run on `pull_request_target` event [#460](https://github.com/neurobagel/query-tool/pull/460) ([@rmanaem](https://github.com/rmanaem))
- [MNT] Automated generation of result examples [#434](https://github.com/neurobagel/query-tool/pull/434) ([@rmanaem](https://github.com/rmanaem))

#### 📝 Documentation

- [ENH] Add -u flag to dataget instruction [#435](https://github.com/neurobagel/query-tool/pull/435) ([@surchs](https://github.com/surchs))

#### Authors: 4

- Alyssa Dai ([@alyssadai](https://github.com/alyssadai))
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))
- Tushar Jamdade ([@Tusharjamdade](https://github.com/Tusharjamdade))

---

## v0.8.1 (Fri Dec 20 2024)

#### 🚀 Enhancements

- [MNT] Updated husky scripts [#419](https://github.com/neurobagel/query-tool/pull/419) ([@rmanaem](https://github.com/rmanaem) [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot]))
- [ENH] Made dataset name hyperlink to dataset `PortalURI` [#411](https://github.com/neurobagel/query-tool/pull/411) ([@rmanaem](https://github.com/rmanaem) [@surchs](https://github.com/surchs))
- [ENH] Refined content and location of `How to access data` button [#409](https://github.com/neurobagel/query-tool/pull/409) ([@rmanaem](https://github.com/rmanaem) [@surchs](https://github.com/surchs))

#### 🏠 Internal

- [FIX] Fix deploy workflow [#412](https://github.com/neurobagel/query-tool/pull/412) ([@surchs](https://github.com/surchs))

#### Authors: 3

- [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot])
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.8.0 (Thu Dec 19 2024)

#### 🚀 Enhancements

- [MNT] Implemented error boundary [#406](https://github.com/neurobagel/query-tool/pull/406) ([@rmanaem](https://github.com/rmanaem) [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot]))
- [REF] Move appzi and plausible to the gh pages build [#400](https://github.com/neurobagel/query-tool/pull/400) ([@surchs](https://github.com/surchs))
- [MNT] Refactored the `DownloadResultButton` [#396](https://github.com/neurobagel/query-tool/pull/396) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Standardized query result files [#398](https://github.com/neurobagel/query-tool/pull/398) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 3

- [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot])
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.7.2 (Tue Dec 10 2024)

#### 🚀 Enhancements

- Revert "Updated formatting of download result files" ([@rmanaem](https://github.com/rmanaem))
- Revert "Updated the `ResultsTSV` e2e test" ([@rmanaem](https://github.com/rmanaem))

#### 🐛 Bug Fixes

- [FIX] Replaced the latest version tag with a baked-in version [#390](https://github.com/neurobagel/query-tool/pull/390) ([@rmanaem](https://github.com/rmanaem) [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot]))

#### ⚠️ Pushed to `main`

- Updated the `ResultsTSV` e2e test ([@rmanaem](https://github.com/rmanaem))
- Updated formatting of download result files ([@rmanaem](https://github.com/rmanaem))

#### Authors: 2

- [@neurobagel-bot[bot]](https://github.com/neurobagel-bot[bot])
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

---

## v0.7.1 (Mon Dec 02 2024)

#### 🏠 Internal

- [REF] Switch experimental auth to auth0 [#380](https://github.com/neurobagel/query-tool/pull/380) ([@surchs](https://github.com/surchs) [@rmanaem](https://github.com/rmanaem))

#### Authors: 2

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.7.0 (Mon Nov 25 2024)

#### 🚀 Enhancements

- [ENH] Updated `How to get data` modal [#370](https://github.com/neurobagel/query-tool/pull/370) ([@rmanaem](https://github.com/rmanaem) [@alyssadai](https://github.com/alyssadai))
- [ENH] Modified the result tables for humans and machines [#357](https://github.com/neurobagel/query-tool/pull/357) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Updated OpenNeuro alert with a link to Neurobagel OpenNeuro utility service [#364](https://github.com/neurobagel/query-tool/pull/364) ([@rmanaem](https://github.com/rmanaem))
- [FIX] Revert "🔄 synced local '.github/pull_request_template.md' with remote… [#348](https://github.com/neurobagel/query-tool/pull/348) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 2

- Alyssa Dai ([@alyssadai](https://github.com/alyssadai))
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

---

## v0.6.0 (Tue Nov 05 2024)

#### 🚀 Enhancements

- [ENH] Made UI responsive for smaller screens [#339](https://github.com/neurobagel/query-tool/pull/339) ([@rmanaem](https://github.com/rmanaem))
- [FIX] Implemented "no pipelines" button [#336](https://github.com/neurobagel/query-tool/pull/336) ([@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [MNT] Created a complete test environment with docker compose [#325](https://github.com/neurobagel/query-tool/pull/325) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 1

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

---

## v0.5.0 (Thu Oct 24 2024)

:tada: This release contains work from a new contributor! :tada:

Thank you, Raya Chakravarty ([@Raya679](https://github.com/Raya679)), for all your work!

#### 💥 Breaking Changes

- [ENH] Implemented logic to allow for querying pipeline name and version [#322](https://github.com/neurobagel/query-tool/pull/322) ([@rmanaem](https://github.com/rmanaem))

#### 🚀 Enhancements

- [FIX] Always prompt login if auth is enabled [#277](https://github.com/neurobagel/query-tool/pull/277) ([@surchs](https://github.com/surchs))
- [ENH] Query tool ai UI integration [#261](https://github.com/neurobagel/query-tool/pull/261) (yourayachakravarty5@gmail.com [@Raya679](https://github.com/Raya679))
- [MNT] Revert `Bump @typescript-eslint/eslint-plugin from 7.16.1 to 8.6.0` [#288](https://github.com/neurobagel/query-tool/pull/288) ([@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [MNT] Removed build docker nightly workflow file [#292](https://github.com/neurobagel/query-tool/pull/292) ([@rmanaem](https://github.com/rmanaem))

####  🧪 Tests

- [MNT] Mocked API calls in `Auth` e2e test [#309](https://github.com/neurobagel/query-tool/pull/309) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 4

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Raya Chakravarty ([@Raya679](https://github.com/Raya679))
- Raya679 (yourayachakravarty5@gmail.com)
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.4.0 (Fri Aug 09 2024)

#### 💥 Breaking Changes

- [ENH] Removed `NB_IS_FEDERATION_API` environment variable [#245](https://github.com/neurobagel/query-tool/pull/245) ([@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [REF] Renamed `NB_QUERY_URL_PATH` env var to `NB_QUERY_APP_BASE_PATH` [#246](https://github.com/neurobagel/query-tool/pull/246) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 1

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

---

## v0.3.0 (Fri Aug 02 2024)

#### 💥 Breaking Changes

- [ENH] Implemented OIDC flow that results in a query sent to the f-API [#205](https://github.com/neurobagel/query-tool/pull/205) ([@rmanaem](https://github.com/rmanaem) [@surchs](https://github.com/surchs))

#### 🚀 Enhancements

- [ENH] Added `NB_QUERY_PATH` env var to configure path variable [#227](https://github.com/neurobagel/query-tool/pull/227) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Made authentication optional on the UI [#214](https://github.com/neurobagel/query-tool/pull/214) ([@rmanaem](https://github.com/rmanaem))
- [MNT] Removed trailing slash from `queryURL` [#235](https://github.com/neurobagel/query-tool/pull/235) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 2

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.2.2 (Fri Apr 19 2024)

#### 🐛 Bug Fixes

- [FIX] Hotfix for handling responses from n-API [#139](https://github.com/neurobagel/query-tool/pull/139) ([@surchs](https://github.com/surchs))

#### 🏠 Internal

- [MNT] Add plausible [#135](https://github.com/neurobagel/query-tool/pull/135) ([@surchs](https://github.com/surchs))

#### Authors: 1

- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.2.1 (Mon Apr 15 2024)

:tada: This release contains work from a new contributor! :tada:

Thank you, Alyssa Dai ([@alyssadai](https://github.com/alyssadai)), for all your work!

#### 🐛 Bug Fixes

- [FIX] Fixed the condition for when federation API's `nodes_response_status` is `fail` [#126](https://github.com/neurobagel/query-tool/pull/126) ([@rmanaem](https://github.com/rmanaem))
- [FIX] Remove attributes with a NULL label [#124](https://github.com/neurobagel/query-tool/pull/124) ([@surchs](https://github.com/surchs))

#### 🏠 Internal

- [CI] Add .github to .prettierignore [#127](https://github.com/neurobagel/query-tool/pull/127) ([@alyssadai](https://github.com/alyssadai))

#### Authors: 3

- Alyssa Dai ([@alyssadai](https://github.com/alyssadai))
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sebastian Urchs ([@surchs](https://github.com/surchs))

---

## v0.2.0 (Thu Apr 11 2024)

:tada: This release contains work from new contributors! :tada:

Thanks for all your work!

:heart: Sauradip Ghosh ([@Sauradip07](https://github.com/Sauradip07))

:heart: Yaroslav Halchenko ([@yarikoptic](https://github.com/yarikoptic))

### Release Notes

#### [MNT] Release new data model ([#118](https://github.com/neurobagel/query-tool/pull/118))

We have updated the Neurobagel data model to allow users to specify phenotypic information at the session level (https://github.com/neurobagel/planning/issues/83). This release updates the query tool so it can understand the new response from APIs.

---

#### 💥 Breaking Changes

- [ENH] Enabled pheno level session for response and query [#112](https://github.com/neurobagel/query-tool/pull/112) ([@rmanaem](https://github.com/rmanaem))
- [REF] Enable handling of partial node response success [#97](https://github.com/neurobagel/query-tool/pull/97) ([@rmanaem](https://github.com/rmanaem) [@surchs](https://github.com/surchs))

#### 🚀 Enhancements

- [MNT] Release new data model [#118](https://github.com/neurobagel/query-tool/pull/118) ([@rmanaem](https://github.com/rmanaem))
- [FIX] Reverted back to installing devdependencies along with dependencies [#117](https://github.com/neurobagel/query-tool/pull/117) ([@rmanaem](https://github.com/rmanaem))

#### 🐛 Bug Fixes

- [FIX] Fixed parsing of `NB_IS_FEDERATION_API` [#88](https://github.com/neurobagel/query-tool/pull/88) ([@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [CI] Set up docker nightly build [#114](https://github.com/neurobagel/query-tool/pull/114) ([@rmanaem](https://github.com/rmanaem))
- [MNT] Add dependabot.yml [#94](https://github.com/neurobagel/query-tool/pull/94) ([@Sauradip07](https://github.com/Sauradip07) [@rmanaem](https://github.com/rmanaem))
- [MNT] Removed `corePlugins` option from `prettier` config file [#87](https://github.com/neurobagel/query-tool/pull/87) ([@rmanaem](https://github.com/rmanaem))
- [CI] adding codespell: fixing one typo [#86](https://github.com/neurobagel/query-tool/pull/86) ([@yarikoptic](https://github.com/yarikoptic) [@rmanaem](https://github.com/rmanaem))
- [CI] Remove GH variable dependence for tests [#80](https://github.com/neurobagel/query-tool/pull/80) ([@surchs](https://github.com/surchs))
- [MNT] Add .prettierignore for CHANGELOG [#83](https://github.com/neurobagel/query-tool/pull/83) ([@surchs](https://github.com/surchs))

#### 📝 Documentation

- [DOC] Updated README.md [#89](https://github.com/neurobagel/query-tool/pull/89) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 4

- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- Sauradip Ghosh ([@Sauradip07](https://github.com/Sauradip07))
- Sebastian Urchs ([@surchs](https://github.com/surchs))
- Yaroslav Halchenko ([@yarikoptic](https://github.com/yarikoptic))

---

## v0.1.0 (Thu Mar 07 2024)

:tada: This release contains work from new contributors! :tada:

Thanks for all your work!

:heart: Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))

:heart: Sauradip Ghosh ([@Sauradip07](https://github.com/Sauradip07))

:heart: Abdul Samad Siddiqui ([@samadpls](https://github.com/samadpls))

:heart: Sebastian Urchs ([@surchs](https://github.com/surchs))

:heart: Deleted user ([@ghost](https://github.com/ghost))

### Release Notes

#### [MNT] Set the app version to `0.1.0` in package.json ([#53](https://github.com/neurobagel/query-tool/pull/53))

The first release of the tool refactored and reimplemented in React and TypeScript.

---

#### 💥 Breaking Changes

- [ENH] Implemented UI improvements [#16](https://github.com/neurobagel/query-tool/pull/16) ([@rmanaem](https://github.com/rmanaem) [@surchs](https://github.com/surchs))
- [ENH] Implemented logic for downloading result [#13](https://github.com/neurobagel/query-tool/pull/13) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Implemented logic for parsing selection from the url search parameters [#12](https://github.com/neurobagel/query-tool/pull/12) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Implemented logic for node selection [#10](https://github.com/neurobagel/query-tool/pull/10) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Implemented query fields [#9](https://github.com/neurobagel/query-tool/pull/9) ([@rmanaem](https://github.com/rmanaem))
- [ENH] Created query prototype [#7](https://github.com/neurobagel/query-tool/pull/7) ([@rmanaem](https://github.com/rmanaem))

#### 🚀 Enhancements

- [ENH] Added Appzi widget [#32](https://github.com/neurobagel/query-tool/pull/32) ([@rmanaem](https://github.com/rmanaem))
- [MNT] Removed `CodeSee` workflow [#33](https://github.com/neurobagel/query-tool/pull/33) ([@rmanaem](https://github.com/rmanaem))
- [DOC] Update Copyright holders [#30](https://github.com/neurobagel/query-tool/pull/30) ([@surchs](https://github.com/surchs))
- Install the CodeSee workflow. [#23](https://github.com/neurobagel/query-tool/pull/23) (86324825+codesee-maps[bot]@users.noreply.github.com [@ghost](https://github.com/ghost))

#### 🐛 Bug Fixes

- [FIX] Fixed the performance issues caused by re-rendering [#39](https://github.com/neurobagel/query-tool/pull/39) ([@rmanaem](https://github.com/rmanaem))
- [FIX] Refactored syncing of the `URLSearchParams` and selected nodes [#25](https://github.com/neurobagel/query-tool/pull/25) ([@rmanaem](https://github.com/rmanaem))

#### 🏠 Internal

- [MNT] Set the app version to `0.1.0` in package.json [#53](https://github.com/neurobagel/query-tool/pull/53) ([@rmanaem](https://github.com/rmanaem))
- [MNT] Dockerized the app [#51](https://github.com/neurobagel/query-tool/pull/51) ([@rmanaem](https://github.com/rmanaem))
- [MNT] Added post-merge hook and updated scripts [#38](https://github.com/neurobagel/query-tool/pull/38) ([@Sauradip07](https://github.com/Sauradip07))
- [CI] Set up GitHub pages deployment CI [#50](https://github.com/neurobagel/query-tool/pull/50) ([@rmanaem](https://github.com/rmanaem))
- [CI] Set up ESLint CI [#47](https://github.com/neurobagel/query-tool/pull/47) ([@rmanaem](https://github.com/rmanaem))
- [CI]  Implement Prettier CI Check for Code Consistency [#44](https://github.com/neurobagel/query-tool/pull/44) ([@samadpls](https://github.com/samadpls))
- [MNT] Added `prettier` support [#35](https://github.com/neurobagel/query-tool/pull/35) ([@samadpls](https://github.com/samadpls))

#### ⚠️ Pushed to `main`

- Setup vitest ([@surchs](https://github.com/surchs))
- Setup Cypress ([@surchs](https://github.com/surchs))
- Setup Tailwind ([@surchs](https://github.com/surchs))
- Setup pre-commit for husky ([@surchs](https://github.com/surchs))
- Setup husky and lintstaged ([@surchs](https://github.com/surchs))
- Setup MUI component library ([@surchs](https://github.com/surchs))
- Setup airbnb eslint ([@surchs](https://github.com/surchs))
- Setup prettier ([@surchs](https://github.com/surchs))
- Vite setup ([@surchs](https://github.com/surchs))

####  🧪 Tests

- [MNT] Implemented component tests [#31](https://github.com/neurobagel/query-tool/pull/31) ([@rmanaem](https://github.com/rmanaem))
- [TST] Implemented e2e tests [#19](https://github.com/neurobagel/query-tool/pull/19) ([@rmanaem](https://github.com/rmanaem))

#### Authors: 6

- Abdul Samad Siddiqui ([@samadpls](https://github.com/samadpls))
- Arman Jahanpour ([@rmanaem](https://github.com/rmanaem))
- codesee-maps[bot] (86324825+codesee-maps[bot]@users.noreply.github.com)
- Deleted user ([@ghost](https://github.com/ghost))
- Sauradip Ghosh ([@Sauradip07](https://github.com/Sauradip07))
- Sebastian Urchs ([@surchs](https://github.com/surchs))
