# CyberGrass 2.0: Potential Winter Kill Dashboard
Interactive dashboard presenting the results of a UAV-based method for detecting
**potential winter kill** in Nordic forage leys.

**Live app:** https://potential-winterkill-dashboard.streamlit.app/

> **Note:** the app is hosted on Streamlit Community Cloud's free tier. If it has been
> inactive, or after a technical update such as a version change, it may show a sleep
> screen. Click **"Yes, get this app back up!"** and wait a minute or two for it to restart.

## About the project
This work is part of **CyberGrass 2.0** (Interreg Northern Periphery & Arctic),
Work Package 2: *Complementing forage scouting with low-cost drone technology*,
Activity 2.2: *Forage Winter Kill Assessment*, at the Swedish University of
Agricultural Sciences (SLU), Umeå, Sweden.

A consumer RGB drone flies over a field, and a U-Net model classifies every pixel as
*green (healthy)* or *non-green (potential winter kill)*. The result is a damage map and a
percentage figure that can be repeated across the spring growing season.

"Non-green" in RGB imagery can also be bare soil, standing water or shadow, which is why
the output is called *potential* winter kill and is validated against field observations.

- **Author:** Yatharth Ratan Gondwana (Erasmus+ Traineeship)
- **Supervisor:** Dr. Julianne de Castro Oliveira
- **Study site:** Röbäcksdalen Field Station, Umeå, Sweden
- **Missions:** 62 UAV flights, 23 April to 11 June 2025, over 6 fields
  (5 natural fields and 1 herbicide-strip experimental field, EXP1)

## Dashboard pages
| Page              | Content                                                                                              |
|---                |---                                                                                                   |
| **Overview**      | Background, study-area map, mission timeline and the seven-step pipeline summary                     |
| **Field Viewer**  | RGB mosaics, spectral index maps and temporal index trends per field, altitude and date              |
| **DL Pipeline**   | Model architecture, training configuration, annotation strategy, performance and prediction overlays |
| **Results**       | Potential winter kill trajectories, ring-plot validation and reseeding priority maps                 |
| **Findings & Discussion** | Interpretation of the results, limitations and conclusion                                    |

## Method in brief
- **Model:** U-Net with a VGG16-BN encoder, 2-class softmax, CE + Dice loss, 128 x 128 px tiles.
- **Training data:** 336 manually annotated tiles (SAM-2-assisted) from fields F12 and EXP2.
- **Two flight altitudes:** low altitude (LA, 0.93 cm/px) and high altitude (HA, 3.67 cm/px), each with its own model.
- **Validation:** ring plots (70 cm hoop) compared against model output in a 4-class scheme.
- **Reseeding priority maps:** High Priority / Monitor / Recovered, based on how persistently.
  a pixel is non-green across assessment dates.


## To Run locally
```bash
pip install -r requirements.txt
streamlit run dashboard.py
```

`dashboard.py` reads its data from the `13_dashboard_assets/` folder next to it
(manifest, metadata CSVs, field mask shapefiles, validation plots and reseeding maps).

## Repository contents

| Path                   | Purpose                                                  |
|---                     |---                                                       |
| `dashboard.py`         | The Streamlit app                                        |
| `requirements.txt`     | Python dependencies                                      |
| `13_dashboard_assets/` | Imagery, metadata, masks, plots and maps used by the app |

## Notes

- `requirements.txt` pins `streamlit==1.62.0` and `plotly==5.24.1`. Newer Plotly versions
  removed `Scattermapbox`, which the study-area map uses, so the Plotly pin should not be
  loosened without updating the map code.
- The app is kept awake by a scheduled GitHub Actions job in the separate
  `streamlit-waker` repository. GitHub can delay or skip scheduled runs, so a sleep screen
  can still appear occasionally.
  
