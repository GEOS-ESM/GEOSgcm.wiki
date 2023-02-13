```mermaid
flowchart LR

CAP --> HISTORY
CAP --> gcm[[GCM]]
CAP --> ExtData
gcm --> agcm[AGCM]
gcm --> ogcm[OGCM]
ogcm --> ocean[[Ocean]]
agcm --> phys[Physics]
agcm --> sdyn[Superdyn]
sdyn --> fv3[[FV3]]
sdyn --> DatmoDyn
phys --> chem[[Chem]]
chem --> GOCART[[GOCART]]
chem --> QuickChem[[QuickChem]]
chem --> CARMA
chem --> geoschem[[GEOS-CHEM]]
chem --> GMI[[GMI]]
chem --> hemco[[HEMCO]]
chem --> MAM
chem --> SC[[StratChem]]
chem --> TR[[TR]]
phys --> rad[[Radiation]]
rad --> Solar
rad --> Irrad
Solar --> RRTMG_SW
Irrad --> RRTMG_LW
rad --> RRTMGP[[RRTMGP]]
rad --> Satsim
phys --> GWD
phys --> Moist
phys --> surf[Surface]
surf --> Lake
surf --> Land
Land --> Catch
Land --> CatchCN
Land --> Route
Land --> Vegdyn
phys --> Turbulence
ocean --> DataSea
ocean --> MOM5
ocean --> MOM6
ocean --> Obio
ocean --> SeaIce
SeaIce --> CICE6[[CICE6]]
click CICE6 "https://www.github.com" "This is a tooltip for a link"
gcm --> mkiau
```