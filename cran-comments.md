## Resubmission

This is a resubmission of PortinariColors 0.4.0. In this version I have:

* Written the DOI in the Description field as a full https URL,
  <https://doi.org/10.1109/TVCG.2009.113>, as requested by Uwe Ligges.
  The previous form, <https://doi:10.1109/TVCG.2009.113>, was malformed.

## Submission

This is an update of PortinariColors (0.3.0 -> 0.4.0). It adds two palettes
(`terra_roxa`, `roxa_terra`) and a `ggplot2` theme (`theme_portinari()`), and
changes one color of the existing `retirantes` palette, as documented in
NEWS.md.

## Test environments

* Local: Ubuntu 24.04, R 4.3.3, with ggplot2 3.4.4 and with ggplot2 3.5.1
* Local: macOS 26.7.3 (aarch64), R 4.5.0
* GitHub Actions: macOS, Windows and Ubuntu (R release), Ubuntu (R devel and
  R oldrel-1)
* win-builder: R-devel

## R CMD check results

0 errors | 0 warnings | 1 note

* checking CRAN incoming feasibility ... NOTE
  The Description field contains <https://doi.org/10.1109/TVCG.2009.113>.
  Please write DOIs as <doi:10.prefix/suffix>.

  The DOI is written as a full https URL at the request of the CRAN team
  (Uwe Ligges) in response to the previous submission of this version.

## Reverse dependencies

There are currently no reverse dependencies.
