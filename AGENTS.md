# HLU Tool ArcGIS Pro Technical Guide instructions

This repository owns the existing ArcGIS Pro technical guide, database schema and configuration reference. Default branch: `main`; check branch, HEAD and working-tree state before editing.

Ordinary guide maintenance may proceed under Andy's explicit task authorisation without a migration task ID, migration architecture approval or access to the migration checkout. Preserve its ArcGIS Pro scope; do not convert it into the QGIS technical guide or change the database schema through documentation edits.

For QGIS-migration tasks, follow the authoritative [shared project instructions](../HLUTool-QGIS-Project/AGENTS.md), requirements and latest approved decisions. Use their task-summary architectural handoff. For non-sibling checkouts, obtain a verified revision from `HabitatFramework/HLUTool-QGIS-Project`; report inaccessible migration dependencies.

Use Sphinx reStructuredText, the existing structure, terminology, cross-references and root [conf.py](conf.py). Preserve explanations and comments. Use British English, retaining identifiers and quoted source text. Check the source code and User Guide together with this guide; report discrepancies in schema, configuration or provider support rather than silently resolving them.

From the repository root, `.\make.bat html` builds HTML and `.\make.bat linkcheck` checks external links. These targets exist but a successful baseline has not been established by instruction setup; use a suitable Sphinx environment and report results/limitations. [Read the Docs configuration](.readthedocs.yaml) uses Python 3.11. Do not install new dependencies or change versions incidentally.

Keep edits focused and preserve unrelated work. Use sanitised examples, never credentials, confidential client information or sensitive habitat data. Follow the shared [version control and publication rules](../HLUTool-QGIS-Project/AGENTS.md#version-control-and-publication): local commits are permitted within an authorised task's scope unless Andy instructs otherwise, while push, merge, publication and release each need his explicit permission, which may be granted for a specific task or branch. A push may trigger documentation hosting, so identify that side effect before requesting permission.
