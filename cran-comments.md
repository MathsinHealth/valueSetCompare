# CRAN submission: valueSetCompare 1.0.2

## Resubmission
This is a resubmission after archival. Version 1.0.1 was submitted to CRAN’s incoming queue but did not reach publication; to avoid version conflicts we are submitting 1.0.2.

## Reason for archival
The package was archived on 2025-07-09 due to errors in examples caused by changes in a dependent package (`eq5dsuite`).  
These conflicts have been resolved, and examples have been updated to ensure compatibility with the latest version of `eq5dsuite`.

## Changes since last CRAN release (1.0.0)
- **DESCRIPTION**
  - Title updated to *Comparing Health-Related Quality of Life Value Sets*.
  - Expanded abbreviations and removed “et al.” to satisfy CRAN spelling checks.
  - Added `Language: en-US`.
- **Spelling & documentation**
  - Added `inst/WORDLIST` (domain terms and identifiers such as HRQoL, EQ5D, COPD).
  - Fixed typos in Rd files and comments; removed stray tokens from examples.
  - Renamed `density_plot_theorical()` → `density_plot_theoretical()` for clarity and consistency.
- **Examples**
  - Example code has been updated to ensure compatibility with the lastest version of `eq5dsuite`.
- **Submission hygiene**
  - Added and updated `NEWS.md` and `cran-comments.md`.
  
## R CMD check results

## R CMD check results
Local/CI checks show 0 ERRORs, 0 WARNINGs, 0 NOTES.

- Platforms tested:
  - OS: Windows 11 x64
  - R: 4.4.2
  - Command: `devtools::check(cran = TRUE)` / `R CMD check --as-cran`

Spell check passes with `inst/WORDLIST`.  
All examples and tests now run successfully with the current eq5dsuite release.

## Reverse dependencies
No strong reverse dependencies to check.