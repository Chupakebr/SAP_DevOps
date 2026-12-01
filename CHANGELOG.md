# Changelog

All notable changes to this document are tracked here.

## [4.6] – December 2026
### Changed
- Section 7.2 (Cloud ALM Integration): corrected Approval Workflow description — QAS is a test environment with no prior approval gate; the correct Feature lifecycle is: Deploy to QAS (Cloud ALM triggers, cTMS executes) → Test Validation → Prod Approval → Deploy to PROD (Cloud ALM triggers, cTMS executes)
- All end-to-end flow diagrams (5.1.1, 5.1.2 ×2, 5.1.3 ×2, 5.2.2) and all Section 7.3 transport routes: replaced "Cloud ALM approval → cTMS import to X" with the correct three-step lifecycle (Deploy to QAS, Test Validation, Prod Approval + Deploy to PROD)
- Section 5.1.2 (CF Environment Release stage): clarified distinction between "Export from CF space" (content already deployed to CF DEV — TR added to QAS import queue) and "Upload MTAR to cTMS DEV node" (cTMS handles DEV deployment); updated both the pipeline pseudocode and Section 6.2 Release stage table row
- Section 5.2.2 (Work Zone): corrected transport direction — content is exported/sent to cTMS, not polled or picked up by cTMS; updated aspect table Transport Mechanism and Deployment Path
- Section 7.4.1 (Deployment Roles): replaced "Approve Transport to QAS" row with "Deploy to QAS (Trigger)" and "Test Validation" rows to reflect the Cloud ALM Feature lifecycle
- Section 7.4.3 (SoD Summary): updated SoD rules and matrix columns to match corrected lifecycle (Upload, Deploy to QAS, Test Validation, Approve PROD, Deploy to PROD)

## [4.5] – December 2026
### Added
- Section 5.1.3: new subsection "Alternative Transport Path: SAP Content Agent Git Integration" — describes two Git storage patterns (source files and transport ZIP), Content Agent sync flow to Cloud Integration DEV, end-to-end flow diagram, and a comparison table between the SAP BTP CI/CD approach and the Content Agent Git approach; recommends the CI/CD approach when automated integration testing is required; source: SAP Community blog post on transporting CAP and integration artefacts directly from Git
- Section 5.1.2: informational note on SAP Content Agent MTAR-from-Git integration as an alternative transport path for Fiori/CAP MTARs (confirmed for GitHub Actions; Azure DevOps pipeline artifact support needs verification before adoption)
- Section 7.3: added alternative Integration Suite transport route via SAP Content Agent Git integration with note that no automated Integration Test stage exists in this path

## [4.4] – December 2026
### Added
- Scope: added SAP Integration Suite (Cloud Integration) as a fourth in-scope application (Sections 1, 2.1, 5.1 intro)
- Section 5.1.3: new chapter — SAP Integration Suite (Cloud Integration) covering aspect table, two credential prerequisites (Process Integration Runtime service key api plan for design-time; integration-flow plan for runtime), full pipeline stages table (General Parameters, Upload, Deploy, Integration Test, Post Actions), and end-to-end flow with Content Agent → cTMS → Cloud ALM governance for QAS/PROD transport; verified against SAP BTP CI/CD official documentation
- Section 6.1: SAP Integration Suite Artifacts scenario changed from "No (not in scope)" to "Yes"; updated Note to reflect new scope
- Section 6.2: added SAP Integration Suite Artifacts pipeline stages table (General Parameters, Upload, Deploy, Integration Test, Post Actions)
- Section 7.3: added Integration Suite transport route
- Table of Contents: added 5.1.3 entry

### Changed
- Section 9.1 (Logging Matrix): split the "Git-supported" row into two — one for SAP BTP CI/CD-managed apps (Fiori, Integration Suite) and one for Azure DevOps pipeline-managed apps (SSAM)


### Changed
- Section 5.1.2 (Cloud Foundry Environment pipeline pseudocode): corrected stage names and sequence to match official SAP BTP CI/CD documentation; added missing **Acceptance** stage (deploy to CF space + WebdriverIO e2e tests); corrected Release stage to show two sub-steps — Deploy to CF Space (standard or blue-green) and Cloud Transport Management (Export from / Upload to); corrected build tool options to MBT/MTA, npm, or Maven
- Section 6.2 (Cloud Foundry Environment table): renamed "Unit Tests" → "Additional Unit Tests"; added **Acceptance** stage row; updated Release stage description to reflect both CF deployment and Cloud Transport Management sub-steps, including blue-green option; added Mandatory column; numbered stages to 7 (Post Actions)

### Notes
- Transport request commit message label: SAP documentation shows the label description as `Transport Request:` (with space) but the example uses `TransportRequest:` (no space) — both appear in the official docs. The example format `TransportRequest: <ID>` is retained in this document; verify with the actual SAP BTP CI/CD service UI when configuring.

## [4.2] – December 2026
### Changed
- Section 1 (Executive Summary): updated SSAM/MDK description to reflect `@sap/mdk-tools` pipeline automation
- Section 5.1 intro: updated SSAM description to reflect `@sap/mdk-tools` pipeline automation
- Section 5.1.1: replaced "Important constraint" blockquote — clarified that no SAP BTP CI/CD scenario exists for MDK but `@sap/mdk-tools` enables automated validation, build, and DEV deployment from Azure DevOps; added reference to [npmjs.com/package/@sap/mdk-tools](https://www.npmjs.com/package/@sap/mdk-tools)
- Section 5.1.1 (Deployment Package Location): introduced two artifact types — DEV deployment bundle (`uploadBundle.zip` from `mdk build`) and transport package (Content Agent for cTMS); removed claim that DEV deployment is manually driven from BAS
- Section 5.1.1 (Quality Checks): replaced "BAS-native validation (manual)" row with automated `mdk validate` CI gate; added `mdk build` and `mdk deploy` pipeline steps; added optional SAST/SCA on JavaScript rules
- Section 5.1.1 (aspect table): corrected CI/CD Platform row ("Not applicable" → `@sap/mdk-tools` in Azure DevOps); updated Build Artifact row to describe both DEV bundle and transport package
- Section 5.1.1 (Prerequisites): renamed section to "Pipeline and Transport Prerequisites"; added `@sap/mdk-tools`, CF CLI + Space Developer service account; updated Mobile Services row to note `--create` flag for first-run setup
- Section 5.1.1 (End-to-End Flow): replaced manual BAS/validate/deploy steps with automated Azure DevOps pipeline steps (`mdk validate` → `mdk build` → `mdk deploy`)

## [4.1] – December 2026
### Changed
- Section 5.1.2: corrected SAP Fiori for ABAP Platform deployment mechanism from "ADT/RFC destination" to SAPUI5 ABAP repository OData service (`/sap/opu/odata/UI5/ABAP_REPOSITORY_SRV`) over SAP Cloud Connector; verified against SAP official documentation
- Section 5.1.2: replaced four-line pipeline sketch with full definition — connectivity prerequisites table (Cloud Connector, SAP_UI 7.53+, OData service, S_DEVELOP auth, technical user), official pipeline stage table (Build, Additional Unit Tests, Malware Scan, Compliance, Release, Post Actions), three CTS transport request ID modes (Job Editor, file, Git commit message — commit message recommended for traceability), and complete end-to-end flow including ABAP CTS lifecycle (STMS release + import) under Cloud ALM governance
- Section 6.2: split single pipeline stages table into two scenario-specific tables (Cloud Foundry Environment and SAP Fiori for ABAP Platform); removed incorrect MTAR/Package/CTMS stages from the ABAP Platform table; added note on SCA gap in the CI/CD service
- Section 7.3: replaced generic Fiori transport route with two distinct routes — one for SAP BTP (CTMS-based) and one for on-premise S/4HANA (CI/CD → Cloud Connector → S/4HANA DEV → STMS → Cloud ALM → QAS/PROD)

## [4.0] – November 2026
### Changed
- Scoped the strategy to three applications only: SSAM (Mobile/MDK), SAP Fiori, and SAP Build Work Zone
- CI/CD is now exclusively the SAP BTP Continuous Integration & Delivery service, limited to its supported pipeline scenarios (Cloud Foundry Environment; SAP Fiori for ABAP Platform)
- Corrected SSAM: no SAP BTP CI/CD scenario exists for MDK — transport is via SAP Content Agent → cTMS with Cloud ALM governance; added architecture diagram and configuration tutorial reference
- Fiori mapped to the two supported CI/CD scenarios for deployment to SAP BTP and on-premise S/4HANA
- Fixed Markdown formatting throughout (lists, code blocks, title block, cross-references)

### Removed
- All ABAP-specific content: S/4HANA PCE Extensions chapter, gCTS, ATC checks, ABAP transport/CTS roles
- Out-of-scope applications: SAP Integration Services, SAP Build Process Automation, SAP Datasphere
- Azure DevOps Pipelines as a CI/CD option (Azure DevOps retained for Git source control only)
- Document Control > Revision History section
- DRAFT and SAP Internal classification markings

## [3.3] – November 2026
### Added
- SIEM integration section (9.4) with log sources, correlation rules, and supported platforms
- S/4HANA PCE Extensions chapter (5.3) covering BAS connectivity, gCTS, Fiori BSP deployment
- ABAP Code Quality section with ATC checks and unit test execution
- Deployment Roles & Authorization Matrix (7.4) for BTP and S/4HANA PCE
- 9.4.3 Supported SIEM platforms table (Microsoft Sentinel, Splunk, IBM QRadar, SAP ETD)

## [3.2] – November 2026
### Added
- BAS → S/4HANA PCE deployment guidance
- Deployment roles matrix
- SIEM integration outline
- SSAM MDK pipeline clarification

## [1.0] – November 2026
### Changed
- Stakeholder review comments incorporated (H. Madania)

## [0.1] – October 2026
### Added
- Initial draft (R. Rodionov)
