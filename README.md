# Coral bleaching — an interactive night dive

An interactive web piece about coral bleaching, made for *The Language to Be Looked At* (MFA, Integrated Media Arts).

Threat words from the IUCN Red List break into white algae and bleach a close-up reef during the four global bleaching events (1998, 2010, 2014–17, 2023–25). Conservation actions arrive as coloured words that only bring the colour back when someone touches them.

**Live:** https://ruoxiiiii.github.io/coral-bleaching/ (sound on, best on a laptop)

Data: IUCN Red List (reef-building corals, Scleractinia); global coral bleaching database V2 (Donner et al.); NOAA Coral Reef Watch; Gove et al. 2023.

---

## Word Selection Methodology

### Philosophy

The visualization translates scientific threat classifications into emotionally resonant language. The goal: make data feel personal without distorting it. Every phrase is grounded in the IUCN dataset but reframed to show human agency—what *we* did, what *we* can do.

### Threats: From IUCN Codes to Emotional Language

| IUCN Code | Scientific Name | Species | Emotional Translation | Rationale |
|-----------|-----------------|---------|----------------------|-----------|
| 11.3 | Temperature extremes | 275 | "the heat" | Direct, universal. Every species faces this. |
| 1.1, 1.2 | Housing & urban, Commercial & industrial | 257 | "the cities on the coast" | Combines related coastal development threats. |
| 4.3 | Shipping lanes | 257 | "the ships" | Simple, visual. |
| 9.1.3, 9.2.3 | Domestic & industrial wastewater | 257 | "what we put in their water" | Sewage, runoff—framed as human action. |
| 11.4 | Storms & flooding | 256 | "the storms grow stronger" | Climate-intensified storms; active verb shows change. |
| 6.1 | Recreational activities | 255 | "our fins" / "our anchors" / "our touch" | Split into 3 items. Assessment text mentions diver contact, anchor damage. Personal pronouns. |
| 8.1.1, 8.2.1 | Disease | 255 | "the disease that follows" | Assessment text: "increased coral disease prevalence and mortality can be linked to reduced water quality." |
| 1.3 | Tourism & recreation areas | 255 | "where we vacation" | Hotels, resorts—framed as our choices. |
| 8.2.2 | Invasive species (named) | 255 | "the starfish that eat them" | Crown-of-thorns starfish is the primary predator. Threat only—no implied human action. |
| 9.5.3 | Air pollution / ozone | 254 | "the acid in the sea" | CO2 absorption causes ocean acidification. |
| 9.3.2 | Soil erosion, sedimentation | 254 | "the soil from our farms" | Assessment text: agriculture (158 species), dredging (28). |
| 5.4.3, 5.4.6 | Fishing & harvesting | 247 | "the nets" | Overfishing removes herbivores that control algae. |

### Actions: Derived from Threats

The IUCN `conservation_needed.csv` lists action *categories* (e.g., "Site/area protection") but not specific interventions. Assessment text describes problems, not solutions.

**Solution**: Derive actions from threats. Each threat implies a human behavior that can change.

| Emotional Action | Species | Derived From | Source |
|------------------|---------|--------------|--------|
| "every emission we stop" | 275 | Temperature extremes | IPCC: limiting warming reduces bleaching |
| "clean the water" | 257 | Wastewater, disease | Gove et al. 2023: water quality linked to disease |
| "build further back" | 257 | Coastal development | Setback = less runoff, less habitat destruction |
| "protect the land" | 254 | Sedimentation | Gove et al. 2023: land-based runoff impacts reefs |
| "let the fish return" | 247 | Fishing & harvesting | Gove et al. 2023: herbivorous fish control algae |
| "tread lightly" | 255 | Tourism & recreation | Reduced physical contact, mindful diving |

### Process

1. **Extract threat counts** from `threats.csv` grouped by IUCN code
2. **Link to assessments** via `assessmentId` to read rationale/habitat/threats text
3. **Identify language patterns** in scientist descriptions (e.g., "linked to reduced water quality")
4. **Translate to first-person** where human agency exists ("we put" vs. "pollution enters")
5. **Preserve threats without agency** as external forces ("the starfish that eat them")
