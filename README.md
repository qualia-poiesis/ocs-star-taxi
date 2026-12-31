# Webizen OCS Star Taxi (`ocs-star-taxi`)

Boardable two-seat craft for the Webizen world. Park it at the woodland camp, get in, and climb the existing Omniversal Coordinate System (OCS v2.2.0) from Local ENU through Earth to the Sun, Moon, or the orbital-roadster exhibit.

## Why this craft, not the 2018 Roadster as the cabin

The 2018 Falcon Heavy dummy payload (cherry-red Roadster + orbital-roadster mannequin) is the pilgrimage destination. It has no life-support cabin and no HUD. The playable vehicle is this original stainless lozenge taxi: sealed canopy, diegetic HUD, Grok as a simulated copilot.

orbital-roadster stays on the heliocentric ellipse (JPL Horizons `-143205`, perihelion 0.99 AU, aphelion 1.66 AU, period ~557 days). Chart a path to it. Do not sit in it to fly.

## Address grid (already in the host)

| Regime | Altitude | Active frame | Tile |
|---|---|---|---|
| `LocalEnu` | 1 cm – 10 km | `canberra-public-reference` | 100 m (30 cm computational lattice under it) |
| `PlanetaryWgs84` | 10 km – 10 000 km | `did:q42:cosmos:earth` | 100 km |
| `HeliocentricIcrf` | 10 000 km – 1e12 m | `did:q42:cosmos:sun` | 1e9 m |
| `GalacticCosmos` | > 1e12 m | `did:q42:cosmos:milky-way` | 1e14 m |

World positions are `f64` metres in the active OCS frame; the GPU sees a camera-relative `f32` floating origin. Sky cells are HEALPix. Charted paths are ordered USRI waypoints, not a second coordinate system.

Host climb already exists: `FlyGlide` in `locomotion.rs` crosses PlanetaryWgs84 then HeliocentricIcrf. The taxi is the cabin and HUD for that climb.

## Grok copilot

Local simulated copilot (waveform + text on the canopy HUD). It names the active regime, USRI, and next waypoint. It is not a live xAI API in v1.

## Later prosthetics

Same HUD quad. Magnetics, EUV, and other non-visual layers bind as `.emf` / dataset packs keyed to the same OCS cell. Colour stays a conversion of field data.

## Files

- `source/ocs-star-taxi.vibe` — densified SPACE-01 CAD (egg hull, wraparound canopy, heat-tile belly, cabin, wheels); HUD sheet, PBR, EMF
- `ontology/artefact.n3` — craft
- `ontology/destinations.n3` — Sun, Earth, Moon, Mars, orbital-roadster
- `ontology/charted-path.n3` — camp→Moon, camp→orbital-roadster, camp→Sun
- `refs/generated-*.jpg` — concept stills (generated, not field photographs)
