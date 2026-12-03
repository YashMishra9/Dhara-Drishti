# Data and Research Feasibility

| Field | Value |
|---|---|
| Document ID | DD-DATA |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Draft / Research snapshot |
| Purpose | Catalogue candidate missions, data products, software, city evidence, and validation needs |
| Last updated | 2026-12-04 |

## 1. Purpose and evidence method

This document records research sources and a verification plan. It does **not** claim that a city has been selected, a data product has been ordered or downloaded, or that a potential reference is available to the team. Mission/product descriptions below are based on official mission/provider documentation where available; city literature is cited as contextual evidence, not automatically as validation data.

Verification sequence for the future pilot:

1. Define candidate AOIs and observation-period ranges only after team review.
2. Query official catalogues for phase-preserving products and record catalogue version/date, product IDs, coverage, orbit direction, mode, polarization, and access status.
3. Check acquisition continuity, common footprint, viewing geometry, auxiliary/orbit/DEM inputs, product volume, and licensing.
4. Investigate potential geodetic references and prior published products for temporal, spatial, geometry, units, and provenance comparability.
5. Estimate local CPU, RAM, storage, and data-transfer needs before selecting a pilot.
6. Preserve query evidence and negative results. No result or access route is assumed until checked for the exact AOI and dates.

## 2. Intended geography

The candidate cities are **Delhi NCR, Kolkata, and Ahmedabad**. They are candidates, not fixed deliverables. The pilot city, boundary, geometry, and observation period are **TBD**. The other two cities are conditional expansion targets after the pilot gate.

### City-wise research context and open feasibility

| Candidate | Published research context | What it may support | What must still be verified | Current selection status |
|---|---|---|---|---|
| Delhi NCR | A 2020 EGU conference abstract reports a Sentinel-1 PS-InSAR investigation; later research also describes Delhi/NCR SAR time series. [R9] | Candidate AOI ideas and literature context; possibly a comparison if period/geometry/spatial support match | Current SLC coverage, exact feasible fixed area and period, acquisition continuity, raw input access, reference observations, CPU/storage feasibility | Candidate only; pilot not selected |
| Kolkata | A 2023 paper reports two decades of InSAR and GPS measurements; a 2025 conference paper also discusses Sentinel-1 mapping. [R10] | Literature and potential leads for geodetic comparison | Availability and licensing of underlying GPS series/maps; observation period/geometry; exact overlap with candidate products; coverage and processing feasibility | Candidate only; pilot not selected |
| Ahmedabad | A 2025 ISPRS Annals paper reports an SBAS Sentinel-1 study using 110 descending Sentinel-1A scenes from April 2020 to December 2023. [R11] | Published context and one candidate period/geometry to investigate | Raw scene access, identical/common spatial support, processing settings, source data, reference availability, and compatibility with future pilot period | Candidate only; pilot not selected |

These publications demonstrate that prior city-specific studies exist; they do not prove that the study's observations or validation data can be obtained or that the published results are comparable to a future Dhara-Drishti run. Do not claim that the proposed computation/transferability question is novel until a broader literature review verifies the gap.

## 3. SAR and InSAR background

SAR instruments record microwave backscatter. For interferometric analysis, the selected product must preserve the information needed for phase comparisons. For Sentinel-1, the Copernicus documentation distinguishes **SLC** products, which contain complex values and phase, from **GRD** products, which are detected amplitude products for which phase information is lost. A GRD product is therefore not a substitute for SLC in a conventional phase-based InSAR chain. [R1]

InSAR processing combines observations acquired from compatible geometries to form interferometric phase. Phase is affected not only by surface motion but also by topography, orbital errors, atmospheric delay, noise, and decorrelation; phase unwrapping and referencing introduce further assumptions. A LOS displacement product is a projection along a viewing direction. Converting it to vertical displacement is not valid without suitable viewing geometry and stated assumptions. [R12]

## 4. Candidate satellite missions and data products

| Attribute | Sentinel-1 | NISAR | ALOS-2 / PALSAR-2 |
|---|---|---|---|
| Mission / operator | Copernicus Sentinel-1; European Commission / ESA mission operations and data ecosystem [R1] | Joint NASA-ISRO mission [R2, R3] | ALOS-2 operated by JAXA; PALSAR-2 instrument [R5] |
| Sensor | C-band SAR | L-band and S-band SAR; NASA lists wavelengths of approximately 24 cm and 9.4 cm [R2] | L-band PALSAR-2 |
| Acquisition characteristics | Multiple imaging modes. Current observation plans and regional cadence must be checked; mission history and platform status affect repeat coverage. [R1] | Mission is designed for repeat observations; exact collection, product, mode, and city coverage must be queried. [R2, R3] | Product/mode-specific acquisition; do not infer phase-preserving archive coverage from a backscatter product. [R5] |
| Data format / phase relevance | SLC contains complex amplitude and phase; GRD is detected amplitude and phase is lost. [R1] | NASA reports validated L-band Level 0–2 collections from acquisitions beginning 2026-10-21, released 2026-11-06; confirm product fields and phase suitability for the chosen workflow. [R2] | JAXA's public ScanSAR Level 2.2 product is normalized radar backscatter/ARD, not proof of an interferometric SLC archive. Obtain the exact phase-capable product and terms separately. [R5] |
| Spatial / temporal coverage | CDSE documents world coverage for SLC archive periods, with non-Europe coverage beginning later than Europe in the current archive description. Query exact AOI and dates. [R1] | NASA and ISRO describe the mission as global L/S-band observation; exact usable collections over a pilot city remain to verify. [R2, R3] | Exact AOI, dates, track, and phase-capable product availability are **TO VERIFY**. |
| Access route | Copernicus Data Space Ecosystem; Bhoonidhi may also distribute Sentinel data in India. Check account, access, product availability, and terms at acquisition time. [R1, R4] | NASA lists L-band access through ASF DAAC and S-band/paired L-band access through ISRO's Bhoonidhi portal. [R2, R4] | JAXA EORC product pages/catalogue; verify exact product access, license, and research-use conditions. [R5] |
| Processing relevance | Candidate primary input for an initial conventional InSAR pilot; no city/date coverage asserted. | Optional candidate, not required by the challenge or baseline; newer products and software compatibility require verification. | Optional alternative/context only after product-level access and processing compatibility checks. |
| Limitations / risks | Archive coverage and cadence depend on acquisition plans; data volume and coherence vary by city/period; SLC selection and precise metadata matter. | Newly available validated collections do not imply continuous coverage over the selected AOI or immediate CPU feasibility. | Public backscatter products may not carry phase needed for InSAR; other products can have separate availability/terms. |
| Project status | **Candidate; no pilot acquisitions queried or selected** | **Optional candidate; no pilot acquisitions queried or selected** | **Research candidate only; no product selected** |

### Sentinel-1 selection notes

The official Copernicus documentation describes Sentinel-1 as C-band SAR and distinguishes SLC and GRD product content. It also documents changes to observation scenarios and product coverage over time. Do not hard-code a generic repeat interval as proof of city-specific temporal continuity; query current acquisition plans and product records for each candidate AOI. [R1]

### NISAR status snapshot

As of the NASA mission page checked on 2026-12-04, NASA states that validated L-band Level 0–2 collections include acquisitions beginning 2026-10-21, with the validated-data release dated 2026-11-06. NASA lists open L-band access through ASF DAAC and S-band / corresponding L-band access through Bhoonidhi. This is mission-level availability, not evidence that a specific city, geometry, date range, or required product is available. NISAR is optional and is not the assumed baseline. [R2, R4]

## 5. Candidate processing software

No processor is selected. Tool suitability must be checked using the actual selected product, a small permitted input, current manuals, installation constraints, and measured CPU/RAM/storage behavior on the team's available hardware.

| Candidate | Purpose and capabilities documented by project source | Inputs / outputs | Operating system and compute implications | License | Relevance / limitation | Status |
|---|---|---|---|---|---|---|
| ESA SNAP / Sentinel-1 Toolbox (S1TBX) | SAR product readers/writers and processing including calibration, co-registration, interferometry, terrain correction; graph processing can run via GUI or command line; docs describe tiled memory handling and multicore support. [R6] | Supports Sentinel-1 and other SAR products; exact graph and output formats must be selected and tested. | Java-based and historically cross-platform; current supported OS/JDK and practical memory needs must be verified for the installed version. Multicore support does not guarantee laptop feasibility. | GNU GPL per ESA S1TBX overview. [R6] | Possible single-tool conventional chain for Sentinel-1; validate stage visibility and reproducible headless runs. | Candidate; not selected |
| ISCE3 | Open-source C++/CUDA SAR-processing library with Python bindings, developed as a NISAR processing platform and designed for general SAR use. Official installation docs describe CPU-only and GPU-enabled Conda packages. [R7] | Inputs and workflow depend on selected application; it is a processing framework/library, not an already-configured Dhara-Drishti chain. | CPU-only package exists; build/dependency complexity and RAM/runtime on student hardware must be measured. No GPU requirement should be added. | Apache 2.0 according to official ISCE3 docs. [R7] | Candidate for modular SAR processing, especially if NISAR compatibility is relevant; no selection on popularity alone. | Candidate; not selected |
| MintPy | Python InSAR time-series analysis; reads prepared stacks such as co-registered/unwrapped interferograms and associated geometry/coherence, performs time-series analysis, and produces LOS displacement products. [R8] | Requires compatible upstream interferometric products; it is not by itself a complete raw-SLC-to-map workflow. | Python package; exact OS, memory, and runtime needs depend on stack size and must be profiled. CPU/GPU behavior should not be assumed without measurement. | Project documentation identifies GPLv3+. [R8] | Candidate downstream time-series/evaluation component, potentially paired with an upstream processor. Interface and metadata compatibility must be verified. | Candidate; not selected |

### Software decision method

For each shortlisted chain, run a small feasibility spike and record: product compatibility; workflow stages exposed; output metadata; reproducibility; CPU/RAM/disk demand; installability on available OS; license; documentation quality; and whether stage timing can be measured. Do not choose SNAP, ISCE3, MintPy, or any other tool without comparing the actual workflow and resource envelope.

## 6. Existing deformation products and validation sources

| Source type | Possible role | Comparability requirements | Availability status |
|---|---|---|---|
| GNSS/geodetic time series | Independent reference if site, component, epoch, reference frame, and quality are suitable | Co-located or spatially representative points; overlap with observation period; compatible 3-D components or justified LOS projection; documented uncertainties and datum | **TO VERIFY** by candidate city; Survey of India geodetic data catalogue is a discovery lead, not proof that needed station series are downloadable. [R13] |
| Published InSAR map/study | Contextual comparison; may be independent only if source measurements/method and period are adequately independent and comparable | Observation period, footprint, geometry, units, sign, reference convention, spatial support, and method/provenance | City publications exist [R9-R11]; underlying maps/data and compatibility remain to verify |
| NISAR or another mission product | Potential cross-sensor comparison if measurement periods and look geometry are comparable | Product level, observation dates, incidence/look vector, processing method, spatial overlap, reference frame, and uncertainty | Mission data availability is documented; city-specific comparable products are not established [R2-R4] |
| DEM / topographic data | Topographic phase correction and geolocation support | Coverage, vertical datum, resolution, voids, license, and processor compatibility | Candidate; exact product/source **TO VERIFY** |
| Groundwater, rainfall, land cover, urban growth, or geology data | Contextual interpretation or stratification, not a substitute for deformation validation | Temporal and spatial resolution, provenance, authority, access rights, and relation to a specific hypothesis | Optional research inputs; no dataset selected |

Published-map comparisons are valid only when observation periods, spatial coverage, and measurement geometry are sufficiently comparable. A map generated from the same SAR acquisitions or a closely related processing chain may not constitute independent validation. Baseline agreement remains a comparator, never ground truth. If no suitable reference exists, report that limitation.

## 7. City feasibility workflow

Do not assign arbitrary scores. For each city, complete an evidence checklist:

| Feasibility dimension | Evidence to collect |
|---|---|
| Satellite observations | Product IDs, phase-preserving level, dates, orbit/pass, mode, polarization, footprints, gaps, catalog query date |
| Geometry | Consistent viewing direction/track, incidence/look geometry, local terrain/layover risks, common overlap |
| Reference observations | Candidate GNSS/geodetic site IDs, period, components, datum, uncertainty, access and license |
| Published work | Study area, time period, satellite, geometry, technique, output units and access to source map/reference |
| Processing feasibility | Input count/volume, expected intermediates, CPU/RAM/storage estimates from a measured small test |
| Urban/environmental factors | Land-cover change, vegetation/water, construction, or other decorrelation/context factors supported by sources |
| Access and licensing | Account, quotas, restrictions, attribution, redistribution rights, external-service costs |
| Decision | Evidence summary, unresolved gaps, scope recommendation; no score unless later justified and pre-defined |

All three candidates remain **TO VERIFY** under these checks. The pilot-selection criteria and required team review are in [DOC01_PROJECT_DEFINITION.md](DOC01_PROJECT_DEFINITION.md).

## 8. Data quality, metadata, storage, and provenance

Before processing, verify product integrity, acquisition date, sensor/platform, product type, orbit, viewing geometry, polarization/mode, footprint, spatial reference, pixel spacing, and availability of orbit/DEM/auxiliary inputs. For pairs/stacks, verify common coverage, temporal and perpendicular baselines when available, acquisition ordering, and compatibility of geometry.

Record quality risks including temporal decorrelation, atmospheric delay, orbit error, residual topography, phase-unwrapping errors, water/vegetation/construction changes, reference-pixel instability, and edge/layover/shadow masks where the chosen workflow exposes them. A high coherence value alone is not proof of deformation accuracy.

Use explicit separation of raw inputs, intermediate products, final map products, and reports. Keep raw inputs immutable, store provider/product IDs and checksums, and version processing/evaluation configuration. Store all dates with timezone/UTC convention; distinguish acquisition time from processing time and time-series reference epoch. Record CRS, transform, output grid, LOS look geometry, units, sign convention, and mask definitions.

No large raw dataset is to be committed to this workspace. The exact local storage layout, backup procedure, raster format, CRS, and retention policy are **TBD**.

## 9. Access, licensing, and open research questions

| Question | Why it matters | Status |
|---|---|---|
| Which Sentinel-1 product level and exact acquisitions cover each candidate AOI/period? | SLC phase is needed for conventional interferometry; archive coverage varies | TO VERIFY |
| Which NISAR products are available over the selected city and compatible with the selected workflow? | Mission-level data access does not prove city-level product suitability | TO VERIFY |
| Are JAXA PALSAR-2 phase-capable products available and redistributable for an AOI? | Public L2.2 backscatter is not equivalent to an interferometric input | TO VERIFY |
| Are reference GNSS/geodetic series accessible with adequate dates/components/uncertainty? | Needed for independent validation, not just map comparison | TO VERIFY |
| Which processor and stack can be run reproducibly on available CPU-first hardware? | Determines baseline feasibility and stage profiling | TO VERIFY |
| What data volume, storage, network transfer, and access limits apply? | Affects resource budget and total-cost boundary | TO VERIFY |
| Can existing published products be compared on a compatible period/geometry/common footprint? | Prevents misleading validation claims | TO VERIFY |

## 10. References

The references below were accessed or checked for this documentation snapshot on 2026-12-04. Product catalogs must be queried again when a specific pilot AOI and period are proposed.

| Ref. | Source | Claim/topic supported |
|---|---|---|
| R1 | Copernicus Data Space Ecosystem, [Sentinel-1 documentation](https://documentation.dataspace.copernicus.eu/Data/SentinelMissions/Sentinel1.html) | Mission/product details; SLC complex phase vs GRD detected amplitude; data archive/access and observation-scenario caveats |
| R2 | NASA Science, [NISAR mission](https://science.nasa.gov/mission/nisar/) | Mission partners, L/S bands, launch, validated L-band release statement, and NASA-listed access routes |
| R3 | ISRO, [NISAR mission overview](https://www.isro.gov.in/Mission_GSLVF16_NISAR_Home.html) | NASA/ISRO mission design and L/S-band context |
| R4 | NRSC/ISRO, [Bhoonidhi portal](https://bhoonidhi.nrsc.gov.in/) | Indian remote-sensing catalogue, Sentinel distribution, and NISAR S-SAR data portal information |
| R5 | JAXA EORC, [ALOS-2/PALSAR-2 product information](https://www.eorc.jaxa.jp/ALOS/en/dataset/palsar2_l22_e.htm) | PALSAR-2 ScanSAR L2.2 normalized-backscatter product; product-specific archive limits |
| R6 | ESA STEP, [Sentinel-1 Toolbox overview, version 14 documentation](https://step.esa.int/main/wp-content/help/versions/14.0.0/snap-toolboxes/eu.esa.microwavetbx.sar.op.sar.processing.ui/general/Overview.html) | S1TBX capabilities, graph/command-line support, memory/multicore notes, GPL license |
| R7 | ISCE Framework, [ISCE3 documentation](https://isce-framework.github.io/isce3/) | SAR framework purpose, Apache 2.0 license, Python bindings, CPU and GPU package options |
| R8 | MintPy, [official documentation](https://mintpy.readthedocs.io/en/latest/) | Time-series inputs/outputs, compatible upstream products, GPLv3+ licensing information |
| R9 | Garg, S. et al., [Land Subsidence in Delhi, India investigated using Sentinel-1 InSAR measurements](https://gfzpublic.gfz.de/pubman/faces/ViewItemOverviewPage.jsp?itemId=item_5002299_1), EGU General Assembly 2020 abstract | Existence of prior Sentinel-1 PS-InSAR research in Delhi NCR; not project validation data |
| R10 | [Two decades of land subsidence in Kolkata, India revealed by InSAR and GPS measurements](https://doi.org/10.1007/s11069-023-06107-6), *Natural Hazards* (2023) | Prior Kolkata InSAR/GPS study context; underlying data and comparability remain to verify |
| R11 | [Mapping Land Subsidence in Ahmedabad City, India: Interpreting InSAR-Derived Land Subsidence with Auxiliary Data](https://doi.org/10.5194/isprs-annals-X-G-2025-613-2025), ISPRS Annals (2025) | Published Ahmedabad Sentinel-1 SBAS study context and reported 2020–2023 descending acquisitions |
| R12 | USGS, [InSAR methods for land-subsidence studies](https://ca.water.usgs.gov/mojave/inSAR-methods.html) | Conceptual LOS displacement and InSAR interpretation caveats |
| R13 | Survey of India, [Data Catalogue](https://surveyofindia.gov.in/pages/data-catalogue) | Geodetic data catalogue as a discovery lead; does not establish access to a required local GNSS time series |
