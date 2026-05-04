# Crystal Structure Database under Applied Strain Conditions (crystal-strain-db)

## Overview
This repository provides crystal structure files (CIF format) for various materials under applied strain conditions. The data includes structure optimization results obtained from first-principles calculations. For computational details fo each materials, see the reference paper.




## Dataset Contents

### Materials
- Fe3Si (_Fm-3m_)
- Co3Sn2S2 (_R-3m_)


### Strain Conditions
For each material, data is provided under the following strain conditions:
* Epitaxial strain: fixed in the in-plane lattice constant, out-plane is relaxed
  - Tensile strain: +1%, +2%... (p1, p2...)
  - Compressive strain: -1%, -2%... (m1, m2...)


## Repository Structure

```
.
├── README.md
├── LICENSE
└── data/
    └── Fe3Si/
        ├── Epitaxial_001/
        │   ├── Fe3Si_001_unstrained.cif
        │   ├── Fe3Si_001_p01.cif
        │   ├── Fe3Si_001_p02.cif
        │   ├── Fe3Si_001_m01.cif
        │   └── ...
        └── Epitaxial_111/
            ├── Fe3Si_111_unstrained.cif
            ├── Fe3Si_111_p01.cif
            ├── Fe3Si_111_m01.cif
            └── ...
```

## Naming Convention

CIF files follow this naming convention:

```
{material_name}_{strain_type}_{strain_amount}.cif
```

**Examples:**
- `Fe3Si_001_p01.cif` - Fe3Si with +1% epitaxial tensile strain on (001) plane.

## License

This dataset is released under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license.

## Reference

If you use data from this database in your research, we would appreciate it if you could cite the relevant paper(s) for the materials you used:

- **Fe3Si**

  S. Hogaki, S. Minami, T. Shimada, "Enhancement of nodal line-driven anomalous Nernst effect in Fe3Si by strain engineering" [Phys. Rev. Mat. 10, 025402 (2026).](https://doi.org/10.1103/7frg-rntw)

- **Co3Sn2S2**

  [TBA]





---

**Disclaimer:** This data is provided for research purposes. Users should validate the data independently for their specific applications.
