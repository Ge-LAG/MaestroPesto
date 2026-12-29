# Ciqual

The repo retains only the XML format of the Ciqual table.

Reason: the XML files are structured by domain-specific tables and convert directly to SQLite/Drift without depending on an Excel reader.

Files retained:

- `alim_2025_11_03.xml`: foods
- `alim_grp_2025_11_03.xml`: groups and subgroups
- `const_2025_11_03.xml`: nutritional constituents
- `compo_2025_11_03.xml`: nutritional values by food
- `sources_2025_11_03.xml`: sources
