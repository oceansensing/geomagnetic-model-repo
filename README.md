# geomagnetic-model-repo

The Earth's main magnetic field from the World Magnetic Models, as gridded data
for the oceansensing.org ocean map: declination, inclination and the total,
horizontal, vertical, north and east intensities on a 0.25° world, each one's
yearly change, and the compass's blackout and caution zones at 0.5° — where the
horizontal field is under 2,000 nT (2) or 6,000 nT (1), as NOAA defines them.
Each grid is the field at the first instant of its month.

Updated daily; the values change when the month turns.

And the Earth's gravity, from the WHU-CASM-UGM2025 model: the free-air gravity
anomaly at sea in milligals on 2.5-minute cells (land, lakes and rivers above
their estuaries blank), the geoid's height above the WGS84 ellipsoid in meters
on 5-minute cells, zero-tide, and the geoid's contour lines.
These do not change.

And the seafloor: the age of the ocean's crust in millions of years on 2-minute
nodes, with how far it stands from the dated points it was made from and where its
authors mark it less certain, both on 6-minute nodes; the thickness of its sediment
in meters on 5-minute nodes; and today's plate boundaries as lines, with the zones
where earthquakes spread. The boundaries' file here gives their sources, their
licenses and what is not drawn; the lines themselves are not in this repository.
These do not change either.

## Sources and credits

NOAA's National Centers for Environmental Information with the British
Geological Survey: **WMM2025** (released 2024-12-17, valid 2025.0 to 2030.0,
DOI 10.25921/aqfd-sd83) and **WMMHR2025** (valid 2025.0 to 2030.0, DOI
10.25921/qb1c-vn52). Both are works of the US Government, free to use and
republish, credited to NOAA NCEI and BGS.

**WHU-CASM-UGM2025**: Liu, Cong; Wang, Zhengtao; Jiang, Tao (2026):
WHU-CASM-UGM2025 The combined global gravity field model up to degree and order
11000. GFZ Data Services. https://doi.org/10.5880/icgem.2026.002 — licensed
under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changed here:
summed on the ellipsoid, rolled off at wavelengths near 16 km, the anomaly kept
at sea alone, the geoid's height given for the International Height Reference
System's potential, the land and ice above it taken out. The shoreline is
Natural Earth's (public domain) with the GEBCO_2026 Grid's, and the heights of
the land and its ice are that grid's (GEBCO Bathymetric Compilation Group 2026,
doi:10.5285/4f68d5c7-45eb-f999-e063-7086abc036fa), in the public domain.

**The seafloor's age**: Seton, M., Müller, R. D., Zahirovic, S., Williams, S.,
Wright, N. M., Cannon, J., Whittaker, J. M., Matthews, K. J., McGirr, R. (2020):
A global data set of present-day oceanic crustal age and seafloor spreading
parameters. Geochemistry, Geophysics, Geosystems, 21, e2020GC009214.
https://doi.org/10.1029/2020GC009214; the data,
https://doi.org/10.5281/zenodo.6782543 — licensed under CC BY 4.0
(https://creativecommons.org/licenses/by/4.0/). Changed here: rounded to 0.1
million years.

**The sediment**: Straume, Eivind; Gaina, Carmen; Medvedev, S.; Hochmuth,
Katharina; Gohl, Karsten; Whittaker, Joanne; Abdul Fattah, R.; Doornenbal, J. C.;
Hopper, John R. (2025). Total Sediment Thickness for the World's Oceans and
Marginal Seas, Version 3 (NCEI Accession 0305030). NOAA National Centers for
Environmental Information. Dataset. https://doi.org/10.25921/xs0z-z845. Accessed
December 22, 2026. CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/).
Described in Straume and others (2019), GlobSed: Updated total sediment thickness
in the world's oceans, Geochemistry, Geophysics, Geosystems, 20, 1756-1772,
https://doi.org/10.1029/2018GC008115.

**The plate boundaries**:

- The ridges and the faults that offset them: Seton and others (2020), above,
  licensed under CC BY 4.0. Changed here: today's lines chosen, sorted by kind and
  thinned, and some left out.
- The trenches and the Himalaya's front: Hayes, G. (2018), Slab2: A comprehensive
  subduction zone geometry model, U.S. Geological Survey data release,
  https://doi.org/10.5066/F7PV6JNV, CC0 1.0.
- The San Andreas, Imperial and Fairweather faults: U.S. Geological Survey (2020),
  Quaternary Fault and Fold Database for the Nation, accessed December 22, 2026,
  at https://doi.org/10.5066/P9BCVRCK, in the public domain.
- The Chaman Fault: Ruleman and others (2007), Probable and possible Quaternary
  faults of Afghanistan, U.S. Geological Survey Open-File Report 2007-1103,
  https://pubs.usgs.gov/of/2007/1103/, in the public domain.
- The East Anatolian Fault from Kırıkhan to Çelikhan: Reitman and others (2023),
  Fault rupture mapping of the 6 February 2023 Kahramanmaraş, Türkiye, earthquake
  sequence from satellite data, U.S. Geological Survey data release,
  https://doi.org/10.5066/P985I7U2, in the public domain.
- The Sagaing Fault from 18.3 to 22.5 N: Reitman and others (2025), Remote surface
  rupture observations for the M7.7 2025 Mandalay, Burma (Myanmar) earthquake,
  U.S. Geological Survey data release, https://doi.org/10.5066/P1RYMWCK, CC0 1.0.
- The other faults, rifts and trenches are drawn for this map, over the GEBCO_2026
  Grid, above, and, off British Columbia and Alaska, the U.S. Geological Survey's
  survey of the Queen Charlotte Fault (Andrews and others 2022,
  https://doi.org/10.5066/P9YGDHIQ). **They are their maker's own, and no license
  is granted for them.**
- The zones: from the earthquakes of the U.S. Geological Survey's ANSS
  Comprehensive Catalog, accessed December 22, 2026,
  https://doi.org/10.5066/F7MS3QZH.
- Many of the ridges and trenches come from Bird, P. (2003), An updated digital
  model of plate boundaries, https://doi.org/10.1029/2001GC000252.
- The speeds: from the plates' motion in ITRF2020 (Altamimi and others 2023,
  https://doi.org/10.1029/2023GL106373) and NNR-MORVEL56 (Argus and others 2011,
  https://doi.org/10.1029/2011GC003751).
