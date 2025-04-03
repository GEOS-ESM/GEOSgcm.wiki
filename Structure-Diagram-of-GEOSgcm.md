Below is a structure diagram of GEOSgcm starting from the CAP. Any box with the double lines like:

![Screenshot 2023-10-25 at 10 50 26 AM](https://github.com/GEOS-ESM/GEOSgcm/assets/2982494/3753d921-c530-49af-b2bd-a8a621660180)

means you are in a new repository.

Any box in a pinkish hue means it is a Community Shared Component:

![Screenshot 2025-04-03 at 10 01 19 AM](https://github.com/user-attachments/assets/032f049f-5a8f-4cf7-9193-7a2b45ff8d81)

```mermaid
flowchart LR

CAP --> HISTORY
CAP --> gcm[[GCM]]
CAP --> ExtData
gcm --> agcm[AGCM]
gcm --> ogcm[OGCM]
gcm --> wgcm[WGCM]
gcm --> mkiau
gcm --> dataatm
gcm --> gigatraj[[GigaTraj]]
wgcm --> umwm[[UMWM]]
wgcm --> ww3[[WW3]]
ogcm --> ocean[[Ocean]]
agcm --> phys[Physics]
agcm --> sdyn[Superdyn]
sdyn --> fv3[[FV3]]
fv3 --> fvdycore[[fvdycore]]  
fv3 --> geos-gtfv3
sdyn --> DatmoDyn
phys --> chem[[Chem]]
chem --> ACHEM[[ACHEM]]
chem --> DNA
chem --> CARMA[[CARMA]]
chem --> GAAS[[GAAS]]
chem --> geoschem[[GEOS-CHEM]]
chem --> GMI[[GMI]]
chem --> GOCART[[GOCART]]
chem --> hemco[[HEMCO]]
chem --> MAM[[MAM]]
chem --> MATRIX[[MATRIX]]
chem --> QuickChem[[QuickChem]]
chem --> RRG[[RRG]]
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
GWD --> ncar_gwd
phys --> Moist
%%Moist --> Bacm
%%Moist --> GFDL
%%Moist --> MGB2
%%Moist --> UW
%%Moist --> GF
phys --> surf[Surface]
surf --> Igni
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
CICE6 --> icepack[[icepack]]
CICE6 --> sis2[[sis2]]
gcm --> mkiau

%% These are community codes
style fvdycore fill:#e69ccd
style hemco fill:#e69ccd
style geoschem fill:#e69ccd
style GOCART fill:#e69ccd
style GMI fill:#e69ccd
style MOM5 fill:#e69ccd
style MOM6 fill:#e69ccd
style CICE4 fill:#e69ccd
style CICE6 fill:#e69ccd
style icepack fill:#e69ccd
style sis2 fill:#e69ccd
style MIT fill:#e69ccd
style umwm fill:#e69ccd
style ww3 fill:#e69ccd
style RRTMGP fill:#e69ccd
style RRTMG_SW fill:#e69ccd
style RRTMG_LW fill:#e69ccd
```