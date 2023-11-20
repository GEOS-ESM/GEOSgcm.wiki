## Following configurations are available when you set up an experiment.


| Configuration number (name) | Atmosphere (nx $\times$ ny) | Atmosphere (IM $\times$ JM) | Ocean nx $\times$ ny (vertical resolution) | Ocean (IM $\times$ JM)
| :-- | :-- | --: | --: | --: |
| 1 (low)    | C12  (1 x 6)  | 12 x 72    | 72 x 36 (50)     |  3 x 2  |
| 2 (medium) | C90  (5 x 36) | 90 x 540   | 540 x 448 (50)   | 90 x 2  |
| 3 (high)   | C180 (30 x 36)| 180 x 1080 | 1440 x 1080 (75) | 36 x 30 |

# Note:
- Atmospheric vertical resolution has to be chosen when setting up your experiment, default is 72.
- Ocean vertical resolution defaults are listed ⬆️. Though they cannot be chosen while setting up experiment, they can be changed easily after the experiment has been set up.
- Sea ice runs on the same tripole grid as the ocean model.
