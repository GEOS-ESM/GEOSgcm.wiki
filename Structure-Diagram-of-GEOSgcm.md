Below is a structure diagram of GEOSgcm starting from the CAP. Any box with the double lines like:

![Screenshot 2023-10-25 at 10 50 26 AM](https://github.com/GEOS-ESM/GEOSgcm/assets/2982494/3753d921-c530-49af-b2bd-a8a621660180)

means you are in a new repository.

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
fv3 --> fvdycore[[fvdycore]]  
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
ocean --> MOM5[[MOM5]]
ocean --> MOM6[[MOM6]]
ocean --> MIT[[MIT]]
ocean --> Obio
ocean --> SeaIce
SeaIce --> CICE4[[CICE4]]
SeaIce --> CICE6[[CICE6]]
gcm --> mkiau
```