
## Unavailable derived calibration ratios

A standard may declare `unavailable_ratios = ["208Pb/232Th*"]` alongside
`aliases`. These quantities are absent measurements, not zero values. A
consumer must not fill them from a general concordia age or use them as primary
calibration targets. The declaration cannot overlap a stored measurement.
UPbRPy preserves it through overlays and merged-library exports and reports a
focused error if such a primary is selected. Other age-derived ratios retain
the usual derivation rules. This marks the removed iolite Th-Pb placeholders
for MAD, McClure, Temora2 and Plesovice without inventing accepted Th-Pb targets.
