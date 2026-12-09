# Release Notes
## Version 1.7.18 – 07/12/2026
**Fixes & Enhancements**
* Updated HL authentication to use a token instead of a username and password, as username/password authentication has been officially deprecated.
* Fixed the ISO 5055 violations ratio calculation related to application maintainability.

## Version 1.17.17 – Sep 22, 2026
**Fixes & Enhancements**
* Developed SAML support for the Highlight instance. Users can now authenticate using a token instead of a password.

## Version 1.17.16 – Sep 1, 2026
**Fixes & Enhancements**
1. Added support for running multiple applications for the full Imaging template.
2. Added a new template that supports both CAST Highlight (HL) and CAST Imaging.

## Version 1.17.15 – June 16, 2026
**Fixes & Enhancements**
1. Fixed the issue with multiple HL applications running simultaneously.
   * Added a new template for HL.
   * Fixed the LOC issue.
2. DELTA Configuration
   * If you have only multiple screenshots, set delta to true in the configuration file.

## Version 1.7.14 – March 16, 2026

1. HL delta implementation.
2. HL template is now flexible to run for multiple applications.
3. Issue with running HL for multiple applications has been fixed.

## Version 1.7.13 – December 26, 2025

1. Updated the installation process to be more reliable.
2. Installation will no longer fail if Python is already installed on the system.
3. If Python is present, the installer will install only the required packages.
4. If Python is not present, the installer will install a secondary Python runtime automatically.

## Version 1.7.12 - December 08, 2025
1. Enhanced Delta Report Functionality
* The delta report now compares data between two snapshots, providing a clear view of changes.
* It accurately highlights what has increased, decreased, or remained unchanged compared to the previous snapshot.
2. Imaging Placeholders Delta Implemented
* Delta calculations are now applied to all imaging placeholders, enabling better tracking of changes over time.
3. Improved Delta Representation
* Current snapshot values are displayed alongside the difference from the previous snapshot in brackets.
* Symbols indicate whether the metric has increased (+) or decreased (−), making trends easier to interpret.
4. Overall Health Factors Added
* Added aggregated health metrics for various components to provide a holistic view of system performance.

## Version 1.7.11 - October 07, 2025
- Delta Report: Introduced functionality to compare two snapshots and highlight variations between scans, enabling users to easily identify changes and trends over time.

## Version 1.7.10 - July 18, 2025
- In Executive Summary Tiles are not getting populated is fixed.
- In Overview Slide Tiles are not getting populated is fixed.
- Cloud Native Compliance Assessment [PaaS]: added % sign for Cloud Maturity, Cloud Scan, Boosters and Blockers.
- In green Impact slide Scores are coming.
- Cloud Maturity sheet: - Effort is in float values
- Cloud Maturity sheet: - Sort NB Roadblocks from “Largest to Smallest”.
- GreenIT-Sheet:- Effort should is in float values
- working as desired for multiple applications.

## Version 1.7.9 - June 13, 2025
- Remediation & Grade Improvement (slide #13) - automate the 4 examples with rules name: top 1 for "Immediate Plan" and "Near-Term Plan", top 2 for "Mid-Term Plan".
- First tab: replace the last column header: "comment" by "Priority" (action plan sheet).
- Second tab: remove the last column "RuleId" (action plan sheet).
- Remove the last column: "Files" (Cloud Maturity sheet).

## Version 1.7.8 - May 16, 2025
- Sort violations highest to lowest for each action plan.
- Cloud native slide: add percentage sign for Cloud Maturity, Cloud Scan, Boosters and Blockers.
- Automate the health factors within the title (last 2 or lowest if below 3).
- Technical Overview and Key takeaways:
	- Table technology distribution: check the Fix Now counts.
	- Table bottom left: automate the health factor within the title (related to the rule in the first row) (slide #9).
- Last line background color (slides 10, 11, 12).
- Fix total violation count in ISO table.
- Open-Source Software (OSS) IP Risk Assessment  (slide #14) :- for the Licenses table, the latest character is trimmed within the last column ("Top 5 latest components").
- Automate the wording about the commented out code lines  (slide #11) :- ("good" if below 1%, "quite significant" if between 1 and 2, "significant" if above 2).

## Version 1.7.7 - April 22, 2025
- Removed downloading feature of com.castsoftware.uc.arg and com.castsoftware.uc.python.common packages from PyPi instead of that these packages are stored in .nupkg file and available under src folder.
- Some other bug fixes.

## Version 1.7.6 - January 7, 2025
- Corrections made to installation
- Added AWS and Microsoft templates

## Version 1.7.5 - October 30, 2024
- Custom tags using Json file 
- Enable table rollover to next page
- General bug fixes

## Version 1.7.3 - April 26, 2024
- Highlight only assessment deck upgrade
  - Summary Page for both portfolio and application level
  - Cloud Ready Page
- Enable text replacement by selection name

## Version 1.7.2 - March 15, 2024
- MRI assessment deck upgrade
  - Application Sizing
  - Strength and Improvement
  - Technology Detail

## Version 1.7.1 - February 13, 2024
- Bug fixes

## Version 1.7.0 - February 13, 2024
- Add spillover
- Add new pages
  - Highlight Cloud Ready 
  - MRI Overview
- Expand action plan warning when effort not found
- Enhance error trapping

## Version 1.6.9 - December 28, 2023
- Enable ARG to be used with the Integrated Dashboard.
- Correct Action priority count.
- Improved error trapping 

## Version 1.6.8 - December 8, 2023
- Add ARG to CAST-Extend
  - Add installation script
  - Update readme file
  - Update GitHub Wiki
- Include Highlight Only and AIP and Highlight templates in extend package
  
## Version 1.6.7 - November 29, 2023
- Rework Highlight benchmark page to be more user intuitive 
- Highlight tiles
  - Add best, worst, industry average to all Highlight tiles
  - Number formatting changes 

## Version 1.6.1 - November 6, 2023
- Add internal table for calculated text replacement (will be moved to external json file)
- Highlight Summary page bug fixes
- Highlight Green Impact page bug fixes

## Version 1.6.0 - November 1, 2023
- Add Highlight benchmark pages
- If PPT file is locked when saving, prompt the user to retry or quit

## Version 1.5.7 - August 31, 2023
- Add Green Impact page
- Correct Value exception error when no OSS and License issues found

## Version 1.5.5 - June 15, 2023
- Show proper technology on AppMarq Slide 
- Correct Value exception error when sizing application

## Version 1.5.2 - February 14, 2023
- Converted to run as a python module 
  - Enable ARG to be run from under OneClick
- Add OSS effort and violations to fix now totals

## Version 1.5.0 - January 26, 2023
- Move common code to python.common package

## Version 1.4.6 - October 4, 2022
- Updates for new overview Slide
- Slider not setting for TQI
- Correct ipython vulnerability

## Version 1.4.5 - January 26, 2022
- Make table rows fit data being filled, remove/add rows accordingly
- Add root cause to strengths and improvement table
- Convert config file to json format
- Move templates to teams
- Updated documentation
  
## Version 1.4.3 - November 18, 2021
- Rename the generated deck to Project <proj_name> - Tech DD Findings
- Generate ISO-5055 side
## Version 1.4.2 - October 26, 2021
- General formatting changes
- Rename Critical violations to Violations under Critical rules (all pages)
- Doc slide - remove * *Health Improvement Categories
- Add the grades improvement table of the "Fix Now" issues within the related slide. Change the title by "Remediation plan for {projectName} - Grades improvement simulation"
- Add the full list of BLOCKERS and BOOSTERS within an embedded Excel sheet on the Cloud readiness slide.

## Version 1.4.1 - September 20, 2021
- Increas daily rate
- Correct Highlight only generation issue introduced in version 1.4.0
- Add document page automation
- Split near and long term issue peron days
  
## Version 1.4.0 - August 20, 2021
### Strengths and Improvement page automation

- Automation of the TQI - Strengths and Improvement page
- Split AIP and HL person days on slide#5 (Action Plan to mitigate)
- Correct issue - miscalculation for the Total $estimate in slide#2 (Overview)

## Version 1.1.2 - July 20, 2021
Corrected the following issues:
- slide 0: substitution are not done for month and year (“{month} {year}”)
- slide 6: near term issues are not displayed (“… plan for near term, including {app1_near_term_vio_txt}…”)
- slide 8: size of the application is not displayed (“{app1_sml_size} size application with…”)
- slide 10: comment ratio and commented-out ratio are not displayed (“… at {app1_comment_pcnt}%.” and “…less than {app1_comment_out_pcnt}%.”)
- slide 18: action plan estimates for mid-term are not displayed (“${app1_mid_term_cost}K implementation cost” and “Max. {app1_mid_term_eff} person-days implementation effort”)
- slide 19: mid-term items are not displayed (“{app1_mid_term_vio_cnt} items should be planned in mid-term…”)
- slide 19: long-term items number is incorrect as it contains mid-term items + long-term items. Therefore, mid-term items must be excluded from this calculation.
