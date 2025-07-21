# GSoC 2025 (Salsa CI Team)

### Introduction

Hi, I am Aayush Raj and I am working on [Salsa CI Pipeline](https://salsa.debian.org/salsa-ci-team/pipeline/) this summer with the awesome awesome [Salsa CI Team](https://salsa.debian.org/salsa-ci-team)!

In a nutshell, I am helping in:

- Improving the pipeline and resolving the issues
- Buildling a statistics dashbaord for Salsa CI Pipeline
- Finding ways to increase the speed of the pipeline

Mostly I am being mentored by Otto Kekäläinen ([@otto](https://salsa.debian.org/otto)) for which I am truly grateful!

## Important Links

Profile: [@44yu5h](https://salsa.debian.org/44yu5h)

Contributing to:\
[Salsa CI Dashboard (Frontend)](https://salsa.debian.org/44yu5h/ci-dashboard): 49 commits \
[Salsa CI Dashboard (Backend)](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend): 23 commits \
[My fork of pipeline](https://salsa.debian.org/44yu5h/salsa-ci): 7 merged MRs, 3 issues

Assigned Issues:\
[#413](https://salsa.debian.org/salsa-ci-team/pipeline/-/issues/413): Create a Salsa CI stats dashboard\
[#412](https://salsa.debian.org/salsa-ci-team/pipeline/-/issues/412): Make Salsa CI pipeline run faster

[Google Summer of Code 2025 Timeline](https://developers.google.com/open-source/gsoc/timeline)

## Contributions

The following are the most significant and trackable contributions made during the program. Other minor tasks, experiments, and planning efforts are omitted.

**Salsa CI Pipeline**: 7/8 merged MRs and 3 issues\
**Dashboard Backend**: 23 commits \
**Dashboard Frontend**: 49 commits

<details>

<summary>
See details
</summary>

<br>

Curious how I aggregated these? Have a peek: https://onecompiler.com/html/43qkebue8

## April (8)

#### _Salsa CI Pipeline_

[\!593 (merged)](https://salsa.debian.org/salsa-ci-team/pipeline/-/merge_requests/593): Add zstd installation to missing-breaks job \
[\!594 (merged)](https://salsa.debian.org/salsa-ci-team/pipeline/-/merge_requests/594): Clean Images job: Add missing arm64v8 images \
[\!595 (merged)](https://salsa.debian.org/salsa-ci-team/pipeline/-/merge_requests/595): Clean Images job: Update Ubuntu release from oracular to plucky \
[\!601 (merged)](https://salsa.debian.org/salsa-ci-team/pipeline/-/merge_requests/601): Docs: Add instructions for uploading public GPG key to keyserver \
[\!602 (closed)](https://salsa.debian.org/salsa-ci-team/pipeline/-/merge_requests/602): Prevent cleanup if more than one pipeline is running on the branch \
[\#433](https://salsa.debian.org/salsa-ci-team/pipeline/-/issues/433): Ubuntu release is different in cleaning and staging job \
[\#437](https://salsa.debian.org/salsa-ci-team/pipeline/-/issues/437): Conditionally skip pipelines for non-impactful file changes? \
[\#438](https://salsa.debian.org/salsa-ci-team/pipeline/-/issues/438): Autopkgtest image is not cleaned for non-default branches \

## May

Took a brief pause for the exams.\
[Archived] Worked on [POC protoype of the dashbaord](https://salsa.debian.org/44yu5h/poc-salsa-ci-dashboard) \
Opened [selinux-team/libselinux/!12](https://salsa.debian.org/selinux-team/libselinux/-/merge_requests/12)\
Worked on drafting plan of action for the dashbaord.

## June (34)

#### _Salsa CI Pipeline_

[\!611 (merged)](https://salsa.debian.org/salsa-ci-team/pipeline/-/merge_requests/611): Fix autopkgtest images cleanup: use STABLE instead of RELEASE \
[\!612 (merged)](https://salsa.debian.org/salsa-ci-team/pipeline/-/merge_requests/612): Use filter-output for blhc job and return artifacts for piuparts \
[\!610](https://salsa.debian.org/salsa-ci-team/pipeline/-/merge_requests/610): Replace the old timeout implementation with new RUNNER_SCRIPT_TIMEOUT variable\
[\!615 (merged)](https://salsa.debian.org/salsa-ci-team/pipeline/-/merge_requests/615): Auto-cancel redundant pipelines when a new pipeline runs

#### _Dashboard (backend)_

[08d02ba5](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/08d02ba57968d777a14c7cec5101b397ce19465b): Initial commit: Save pipelines, jobs and packages to DB, and serve data to frontend\
[e62d2e6e](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/e62d2e6e4126769c4a684f5feeb7fad656db0bbe): Remove keep alive cron job since it doesn't function as expected; use external service temporarily\
[a823ce50](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/a823ce50b32534d4259b533915f6732bb7e741cd): Switch to cron package for UTC based cron jobs\
[9d6ebc2f](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/9d6ebc2f810e259b8c36302c9066851d26ebd531): Add sample data for merge requests and commits in a repository\
[1fd14ba9](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/1fd14ba91ab48318da8f41f40396462a0b30048c): Add schema for merge_requests table\
[622d8362](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/622d8362170615992a19dbb3a6cb817c9f79faea): Add merge request tracking functionality\
[12f85952](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/12f859527f632e8fbdbc16368dcd86e66ad618a8): Implement cron job to periodically fetch new merge requests\
[532eefb6](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/532eefb6bc024f8dca7b91bb89fad33257618152): Add schema for job_types table\
[a82fd485](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/a82fd485678c53916f89bb8a8482d03e6c9a66a5): Implement job types for better organization of jobs\
[4519453a](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/4519453a04ff3a00498cafd00abca3f28ce21e81): Add endpoint to manually trigger pending pipelines check\
[352f32a9](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/352f32a9d11a2dc67bb262f00c788fc66fa6b125): Enable cascading deletes on related foreign key constraints\
[d450514f](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/d450514f20a85267932f6ab2c9f5183c37064d39): Add schema for statistics tables\
[be62dc80](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/be62dc8018953e3a5d46a5b9bb89f805fcabcfa2): Implement cron jobs for statistics calculation and insertion\
[784255cd](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/784255cd90eebbf21609381b61bbb5169aae2f8c): Set server timezone to UTC and log current server time at startup\
[fcc7c4d9](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/fcc7c4d93efe7ac65f75a3a9146730ff3de04a13): Only calculate job type stats for official Salsa CI jobs\
[876ed110](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/876ed1101ce32a221f2f1035eacee84ff8746423): Fix the issue where some pending statuses weren't rechecked for final state

#### _Dashboard (frontend)_

[a4b70b0b](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/a4b70b0b05d1f9d4aa2b66f5f84e8458ba166ec5): Initial commit: Dashboard w/ List views for packages, pipelines, and jobs\
[5dcccca0](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/5dcccca09511e71a1000b7e824eb4f6347274b1a): Add README.md\
[c6006ba4](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/c6006ba4c32a8cbd713bded3bd8c194dc8543128): Add a yaml template to extend salsa-ci extract-source job for registering pipelines\
[cc06a3bd](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/cc06a3bd81b8760161fdbab3fe2862796fd9a574): Implement maintenance mode controlled by environment variable\
[19e24819](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/19e24819ec9a0cc2c03c0517f6657b1bd419cd6b): Only allow manual pipeline runs from the Gitlab UI\
[51e2a64c](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/51e2a64ca27e9602b5f8d66a6d00b296a424d25d): Conform to changes in the backend: Addition of job types\
[3dc1d257](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/3dc1d2572386145529ba1214f9eb58021abb8a62): Change font family to Urbanist from default Inter\
[34ac7cfe](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/34ac7cfe92fcbb59d723107cba6f1f42174cdd7d): Add the missing link in Readme\
[89391dd6](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/89391dd62bf614c15d017fdf28585587cef25f49): Add a light themed gradient background\
[ef8d29c5](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/ef8d29c5d106fddbeaef2a7d5820378bf519b2df): Add a custom card for the UI to components\
[b91df676](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/b91df6762e711afe46e65c2bc11915246b0538c4): Add empty HomeScreen page and implement basic routing structure\
[b763e003](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/b763e003f1fdb2b10a355ada62e6da91e01188e5): Add Navigation Bar component with logo and theme switcher\
[3caa0731](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/3caa0731311bdff88bce37151dbd48f04b8614b2): Import background styles globally and fix background scroll issue\
[1e8a4147](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/1e8a4147b1e97b653baf7951a63436ef1171866d): Add API endpoint and type definition for dashboard statistics\
[08c4dbcf](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/08c4dbcfb0b927ae4271c9468898ac7748836f06): Add stats section to HomeScreen and some layout updates

## July (45)

#### _Dashboard (backend)_

[ebea5b7c](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/ebea5b7ce6d086c08c0c37f5a204708b5f394afd): Implement stats route to get stats for the dashboard\
[64f0754a](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/64f0754a71b6ba20309378fe83c7e63678921ac8): Update the stats backend to conform to the addition of pipeline stats graph in the frontend\
[19c47ff1](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/19c47ff13c90046df8f5090e170a959451549d8d): Implement endpoint to fetch all the jobs of the required job type\
[c85044f5](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/c85044f5a3906d9299eeb7adaeb635d1d9e33c83): Implement endpoint to fetch stats for line chart of the required job type\
[4581ed5e](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/4581ed5e5c71b70b3516e3fac2fb9947b85590c1): Implement sorting, filtering, and pagination for getJobsByJobType using filterUtils\
[cc06f812](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/cc06f8122c0c277e901447c984512ae54ce47ec9): Implement getAllPipelines enddpoint with filtering, sorting, and pagination\
[68ada01a](https://salsa.debian.org/44yu5h/salsa-ci-dashboard-backend/-/commit/68ada01a41f3e147ec712e891dc7f37de6c5e3d5): Modify merge requests' endpoint to fetch MRs within a date range

#### _Dashboard (frontend)_

[649bef83](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/649bef83881f4a348e3932025542607c69b94f35): Modify CustomCard to accommodate any custom header content\
[ac6c1b15](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/ac6c1b159461c9d2a29d981a75c1ef7ee2a96057): Add Table with filters for Job Types to Home screen\
[ffba68eb](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/ffba68eb0be640682bdd668be0e85f1e6a7bf691): Implement and add pipeline stats graph component to the Home Screen\
[d1fd9639](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/d1fd9639ef2d0aee9f9284cf90e6007d82243242): Move the pipeline stats graph's duration selector to the header fo the CustomCard\
[2bef1fef](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/2bef1fefd5ebff7ae5c5ec4e000fdb97c0e0b2c0): Change the primary color and a few subsequent miscellaneous UI modifications\
[48f8c290](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/48f8c2903037ce2426b75801127fc8fb8b19f0ac): Refactor JobTypesTable to encapsulate CustomCard and filter controls\
[b5a73c9d](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/b5a73c9db0e1362687c15e3ce065d2dac3bf17cc): Implement route for job-types/:jobTypeName and the page for jobtypes\
[f5e29e2a](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/f5e29e2a5e616c93a418ebb453d7f500810e0913): Modify the CustomCard to have an optional body content and transparent background\
[601f195b](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/601f195b65fec437f7d3114585a44d0c79b4d584): Decouple and separate the line chart component from PipelineStatsGraph\
[e097d88d](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/e097d88d4f437e2684c2de0996dc9be1f77b01a7): Add Line Chart to JobTypeDetails page and relevant helper functions\
[f03fba56](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/f03fba56701efdb52322f4c5998833273f0ceb46): Add sparklines to JobTypesTable on home screen to show sucess rates of last 7 days\
[8f236f01](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/8f236f01e7d4104539fbb84e9c1a09943f993d50): Fix infinite loading of the chart on initial render and basename in BrowserRouter\
[a17d04ed](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/a17d04ed117055342505e11963bd07913a84e3f7): Implement desktop-only view restriction for small non-optimized screen sizes\
[d2ec2bfe](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/d2ec2bfe21ca0e04e1a1a014a4e935dc11fef66b): Replace github icon with gitlab's and add react-icons package\
[209fa2bf](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/209fa2bf6c1019bd303557e429e1e877da15d5c1): Add GitlabChips component to replicate Gitlab status chips\
[c68f5c38](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/c68f5c38284b67172956d35a6ecb8d17f72f411e): Create shared CIStatus type and mapper utility\
[e9c399ab](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/e9c399ab9c90d8ef0edd9bf74207f448a610e695): Create EntityCard component used in grids of all entities (jobs, pipelines & packages)\
[5aa9a0fc](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/5aa9a0fc226ec2689b58d800f978024755311282): Add duration formatter utility for human readable durations\
[9804d3bd](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/9804d3bd9d62b6d1400ee783b09d5430351c6063): Implement filters, sort, and pagination to the Grid view of jobs in JobTypeDetailsScreen\
[3a56c4ec](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/3a56c4ec3c431c3d0a0d82787cfca11768c3a504): Add missing timestamps, add link to the project, and enhance the design\
[5aee1269](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/5aee1269f14e8b44e6ea870de4d1d04055ac0e68): Refactor JobTypeDetailsScreen to extract reusable EntityGrid\
[1a4d286c](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/1a4d286c7fa2e2bf695ed0ff6ffc9c218731d541): Disable ESLint padding-line-between-statements warnings for variable declarations\
[08eb36f7](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/08eb36f79623ec8866967d1a08b7f1191730fe1d): Refactor EntityCard: create interfaces, apply design tweaks, and rename project variable\
[484cb824](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/484cb824c5cb2ffca7f432f7cb0a707dd1fc67ef): Add Navbar Items to the Navbar and show temporary toast for unimplemented pages\
[11a862ea](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/11a862ea473ba5d703bafe4223c2c93e93b5c7f7): Add modal for filters in the EntityGrid\
[b1181be4](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/b1181be498d7741060d2fa4a67dd26adc70db5c2): Refactor EntityCard: a separate timeInfo interface and fix layout for missing timeInfo items\
[7b1e5850](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/7b1e585080695a819225c00226c2f2d694dece7d): Implement modal for filters and enchance the EntityGrid with several design tweaks\
[fddb4517](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/fddb4517050cf671ffac947f627028486e9564d9): Implement pipelines screen to browse filterable list of all pipelines with line chart\
[e6cd5b91](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/e6cd5b91fc41498b00d46edc737a3d384e29f1db): Add pipeline relevant information to EntityCard\
[7cff81bb](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/7cff81bba4b058e1c5eed76cf2c7558299feaf67): Implement MR markers of the authors' avatars on the LineChart component (wip)\
[9de3e1e5](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/9de3e1e56f42b878e2a91867bd5cb05e83ec3ee6): Enhance design and content of the MR marker's tooltip in the LineChart and standardize avatar size\
[78c5ae30](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/78c5ae3064c47ecfcab550357e53b3b5bb2e0cbf): Implement dropdown and customization options for merge request marker\
[fa90f97a](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/fa90f97ad495d93e5371349c038429d3dcea64d9): Implement modal for merge requests which triggers on marker's click
[d6e07f7f](https://salsa.debian.org/44yu5h/ci-dashboard/-/commit/d6e07f7f9feba1a72bce4acbb004b887e66acfe3): Fix delayed LineChart rendering caused by merge request loading state

</details>
<br>

# Salsa CI Pipeline Dashboard (frontend)

The frontend is a React-based dashboard that visualizes the pipeline, jobs and packages data from the Salsa CI pipelines which are registering using the [register-salsa-ci-pipeline](https://salsa.debian.org/44yu5h/ci-dashboard/-/blob/main/register-salsa-ci-pipeline.yml?ref_type=heads) yaml. It presents charts, tables, and cards with support for filtering, sorting, and duration selection for targeted monitoring of the pipeline health, job types, merge requests, and package information. This also positions itself as an exploration tool.

## 1. HomeScreen

The dashboard's structure is pretty simple, with homescreen primarily consisting of stats for overview of pipeline health, and a probeable table of Job types. As seen in the [screenshot](#img-homescreen), the first row container is divided into 1:3 ratio:

- The left card consisting of global stats for the Salsa CI
- The right card has the line chart comprising mainly 3 plotted lines for total, passed and failed pipelines.
  - The line chart has header actions for changing duration for the plotted values, and a button for toggling MR markers on the chart.
  - On hovering over the line chart, one can see the x-slices tooltip displaying numbers for the corresponding x value (time).
  - The MR button presents a dropdown with options to enable the MR markers on the line chart, adjust the size of those markers, and disable x-slice tooltip.
    - The MR markers when toggled, show avatars of the authors of the MR on the line chart at the time when it was merged at on a layer overlaid on the line chart.
    - Hovering these MR markers reveals a tooltip which gives Author info, MR's IID, merged time and title of the MR. [(screenshot)](#img-mr-tooltip)
    - Clicking this marker will open a modal overlay, which presents the details of the MR, including description, in the modal itself and a button to navigate to the MR on Salsa. [(screenshot)](#img-mr-modal)
- Below these we have a table for Job Types, which mainly are for quick summary and provide a gateway to their respective detailed pages. This page is discussed later in this document. Each table item consists of its details and a mini line chart with success rate in the past 7 days. The color of the chart would change to red if the success rate decreases a set threshold limit (and the backend would send an alert)

<br>

<details>
<summary>Expand Technicalities</summary>

The page consists of a NavigationBar with a logo, site heading and menu items for navigation.

- **CustomCard:** The cards component is named `CustomCard` and provides a consistent structure and look to the respective contents. This component consists of 2 layers, an outer card (with transparency and backdrop), and an inner card which consists of the child(ren). The outer card has a header with options to add title, short description, and any number of headerContent, i.e. any action items (here MR toggle and duration dropdown)
- **LineChart:** For the line chart we are using `ResponsiveLines` from the `nivo` package. We have x-slices (which provides a tooltip for stats of that x position), area fill, and x-y grid for proper visualization. Upon toggling the MRs or changing durations, the stats are fetched (again) from the backend.
- **MR markers & modal:** The closest data point present on the line chart relative to the merged time is calculated and the marker is then mapped to that point. For avatar we use the `<foreignObject>` tag, and the Avatar and Tooltip components from the HeroUI library. Upon click, a modal appears with more details on the clicked MR. The modal is implemented using HeroUI's modal component and the markdown description is parsed and themed using the `markdown-it` and `github-markdown-css` packages.
- **JobTypesTable:** The table consists of all the recorded job types in the registered pipelines. These jobs are manually marked to be of Salsa CI origin or an external one. We only calculate the stats for the jobs that belong (origin) to the unmodified official Salsa CI pipeline.
  - A search bar and origin selector is provided to locate and filter the jobs. Default view consists of jobs with `salsaci` origin.
  - For sparklines, we are using `react-sparklines` package to visualize the success rates in the past 7 days.
  - Each table item is clickable and will navigate to the `JobTypeDetailsScreen` at `/job-types/:jobName`. This page is further discussed below.

</details>

<br>

<details open>
<summary>Expand Screenshots</summary>

<div id='img-homescreen'></div>

![HomeScreen](assets/HomeScreen.png)\
_Alt: Home screen with stats card, line chart, and job types table_

<div id='img-mr-tooltip'></div>

![MR marker tooltip](assets/MR_tooltip.png)\
_Alt: Line chart with MR markers' layer and its tooltip_

<div id='img-mr-options'></div>

![MR options](assets/MR_options.png)\
_Alt: MR dropdown options_

<div id='img-mr-modal'></div>

![MR modal](assets/MR_modal.png)\
_Alt: MR modal with the parsed markdown description_

</details>

## 2. Job Type Details Screen

Upon clicking on any of the job types in the job types table in the homescreen we are redirected to that job type's details page. This page mainly comprises of the same line chart component described above, and a grid view for all the jobs for that job type. For the nomenclature, we are calling this as an Entity Grid consisting of Entity Cards, where entity could be any of jobs, pipelines, or packages. [(screenshot)](#)

- The Entity Grid has mini cards (entity cards) describing each job's status, package, duration, job id, and timestamps. These entity card components can hold information regarding any entity.
  - Upon hover a slide-in drawer slides out from under the entity card. This slide-in drawer is intended to store lesser relevant data (like started and finished date), and some action buttons like that of to see the Entity on Salsa. [(screenshot)](#img-jobTypeDetails)
  - Each entity card consists of a custom built Gitlab-like status indicator, which upon hover of the card, expands from iconOnly to a full length chip. [(screenshot)](#img-entityCard)
  - We have links to the job on Salsa in the slide-in drawer, and to the package from the link on the main card.
- The Entity Grid consists of a sort filter, and show-per-page selector.
  - The sort button offers a dropdown with various sort options like that of by start date, finish date, duration, and status of the job. Clicking the dropdown item again will change the sort order. [(screenshot)](#img-gridSort)
  - The filter button reveals a modal on click, which consists of primarily 3 categories - status, duration and date range. These filters are applied upon clicking the apply button. [(screenshot)](#img-gridFilter)
- The entity grid is equipped with paginations and the number of items-per-page (24-120) can be selected from the selector on the header.

<details>
<summary>Expand Technicalities</summary>

- **EntityGrid:** The entity grid is composed of header for sort, filter and page limit. The filter params are sent to the backend where the filter queries are built and the relevant rows are returned. We use dropdown, modal, and the select components from the HeroUI library.
- **EntityCard:** The entity card is the card to hold info about any entity and is made of 2 layers - a main card and a slide-in action panel.
  - The slide-in action panel is mostly intended for the not-so-important information and action buttons. The slide-in panel has backdrop effect and translates 2/3 in y direction.
  - The entity card has props for general info like title, description, gitlabUrl, timeInfo, and entity info (jobInfo, pipelineInfo, packageInfo). These props are then mapped aptly to the card according to the entity type.
  - Hovering translates the slide-in panel and expands the gitlab chip with `transition-all` effect. The gitlab chips are designed to replicate the look of Gitlab's status chips in the `GitlabChips` component.

</details>

<br>

<details open>
<summary>Expand Screenshots</summary>

<div id='img-jobTypeDetails'></div>

![JobTypeDetails](assets/JobTypeDetails.png)

<div id='img-entityCard'></div>

![EntityCard](assets/EntityCards.png)

<div id='img-gridSort'></div>

![EntityGridSort](assets/EntityGridSort.png)

<div id='img-gridFilter'></div>

![EntityGridFilter](assets/EntityGridFilter.png)

</details>

## 3. Pipelines Screen

The pipelines Screen follows a similar layout and components as present in the job type details page. We have a line chart component on the top followed by an entity grid.

- The entity cards for pipelines have a few differences in the content as compared to job cards. We have additional fields for ref and commit sha. The other basic structure are pretty much the same as described earlier.

<details open>
<summary>Expand Screenshots</summary>

![Pipeline Screen](assets/PipelineScreen.png)

</details>
<br>

# Salsa CI Pipeline Dashboard (backend)

The backend is a Node.js/Express RESTful API server that supports the Salsa CI Pipeline Dashboard (frontend). It aggregates, processes, and serves the data from Salsa for frontend, including jobs, pipelines, packages, job types, merge requests, and statistics. As of now, this is hosted on a free instance on render.com.

Note: We have used the term **packages** and **projects** interchangeably at multiple places. We intend to stick with project terminology from now on and gradually rectify the term **packages** in all the places, since it is more in sync with what Gitlab uses and avoids confusion.

## 1. Architecture & Data Flow

- **API Structure:** The backend provides RESTful endpoints for jobs, pipelines, package, job types, merge requests, and statistics. Each of these fields has its own controller, model, and route, following the MVC model.

- **Database:** Tables are designed for each entity (pipelines, jobs, packages), job types, merge requests, and stats (pipeline and jobtype - hourly and daily). Stats tables store hourly and daily aggregates for historical analysis. This seemed like a better approach than to calculate the stats each time directly from the database, reducing the load on it.

- **Data Fetching:** The backend fetches and updates data from Salsa using cron jobs at specific intervals and follows UTC. The cron jobs are responsible for probing, fetching, and inserting the details for the registered pipelines into the database, for updating merge requests from the Salsa CI Pipeline repo, and for calculating and inserting the stats in real-time.

- **Stats Calculation:** Hourly and daily statistics for jobs (of each job types) and pipelines are calculated and stored. These are calculated and inserted into the database. We only account for realtime data for calculating stats which might not take some of the data into account for say when there is a downtime. We are aware of this loop-hole and intend to solve this in the near future by using housekeeping cron jobs to account for these edge cases.

## 2. Components

- Controllers: Handles HTTP requests, validate input, and coordinate between models and responses.
- Models: Encapsulates database queries and business logic for each type.
- Routes: Defines RESTful endpoints and map them to controllers.
- Cron Jobs: Periodically updates pipelines, merge requests, and stats.

## 3. Technical details

- Pipeline Registration: New pipelines are registered via the /pipelines endpoint. Details are fetched from Salsa and stored, including associated jobs and packages.
- Job Types: Job types are classified as of salsaci or external origin. Only unmodified official Salsa CI jobs are used for statistics calculations.
- Stats Calculation: Hourly and daily stats are calculated using SQL aggregation queries and stored in dedicated tables. These stats are exposed via endpoints for charts and other presentations.
- Merge Requests: MRs are fetched from Salsa, stored, and exposed for marker overlays on frontend charts. Author info and related metadata are sent for the MRs merged in the requested period of time.
- Filtering & Pagination: Some endpoints support filtering, sorting, and pagination for targeted fetching and the other endpioints are adapting to this too wherever applicable.
- Success Rate Alerts: If a job type’s success rate drops below a threshold, the backend can trigger alerts (for frontend visualization only as of now). We intend this alert to be sent on a matrix group in the future as well.

## 4. Endpoints

The endpoints support filtering, sorting, and pagination where applicable and typically accept query parameters like duration=7d or duration=24h for time-based aggregation.

<details> <summary>See some of the most frequently used endpoints</summary>

```
PUT    /pipelines/                   // Register a pipeline
GET    /pipelines/all                // List all pipelines (with filters, pagination)
GET    /pipelines/:id                // Get details for a specific pipeline
GET    /pipelines/check-pending      // Manual trigger for pending pipelines check

GET    /jobs/all                     // List all jobs
GET    /jobs/:id                     // Get details for a specific job
GET    /jobs/job-type/:jobTypeName   // Get jobs by job type

GET    /job-types/                   // List all job types
GET    /job-types/:name                // Get details for a specific job type
GET    /job-types/origin/:origin     // Get job types by origin

GET    /packages/list                // List all packages
GET    /packages/:id                 // Get details for a specific package

GET    /merge-requests/              // Get details for MRs in a specific duration
GET    /merge-requests/json          // Get all merge requests

GET    /stats/pipelines              // Get pipeline stats (supports duration filter)
GET    /stats/job-types/:jobTypeId   // Get stats for a specific job type
GET    /stats/dashboard              // Get stats for the dashboard homescreen
```

</details>
