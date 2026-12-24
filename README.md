# freebird.report-template-extensions.f-04-01-f-05-01

SM Cubes 2.0 module in the v1.3.0 publication.

Repository: https://github.com/FreeBIRDHub/freebird.report-template-extensions.f-04-01-f-05-01

Import `prototype_repo_manifest.json` using the standard module repository workflow.

## What this module is for

A report annotates its rows and columns in its own vocabulary, and the semantic-integration mappings derive the reference layout from those annotations. C 07.00.a fixes `EBA_qEEF` to `eba_qPL_qx2000`, and no annotation of its names a variable its output layer cube carries, so both of its layouts are correct.

`freebird.report-template.f-04-01` and `.f-05-01`, which carry the ECB templates from v1.1.0, annotate in the reference vocabulary instead -- `TYP_FNNCL_ASST_INSTRMNT_ANNX_V` fixed to `TYP_INSTRMNT_1114`. The non-reference layout renders those annotations as published, so it reported the reference variables rather than the EBA ones the ECB's template fixes.

Those repositories' v1.0.0, the earlier content from the eil67 line, publishes exactly the EBA annotations, for the same tables and the same header ids. It cannot be pinned alongside v1.1.0: each also defines rendering table `F_04.01` / `F_05.01`, its 20 headers, 19 cells and 20 table-headers, every one colliding with the ECB template's. This module carries their `cube_structure_item_to_header` rows and nothing else, so it adds no identity and collides with nothing -- the rows attach to headers the ECB templates already define.

Row ids run from 23000, above every `cube_structure_item_to_header` id in the release closure, so they cannot collide with a pinned module's.

Module content versions are preserved separately from the publication tag. `PUBLICATION_PROVENANCE.json` records payload checksums and original module metadata checksums.

## Renamed in v1.1.0

Published up to v1.0.0 as `freebird.report-template-extensions.f-04-01-f-05-01-ecb`. freebird.report-template.f-04-01-ecb and .f-05-01-ecb, whose headers it annotates, are published as freebird.report-template.f-04-01 and .f-05-01 from v1.1.0; it depends on those at v1.1.0, the same content. Its rows still come from freebird.report-template.f-04-01 and .f-05-01 v1.0.0, the earlier eil67-line content of those repositories.
