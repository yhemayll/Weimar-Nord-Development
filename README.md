# Weimar Nord 2030 – interactive 3D model

IUDD studio, Weimar Nord "Behind the Station", Phase 3.

An interactive 3D model of the 80.4 ha site in 2030, once the mobility hub is open. It shows:

- existing buildings, streets, trees and green areas
- the simplified mobility hub
- the proposed housing: H1 (works quarter), H2 (flats over Lidl) and H4 (senior house)
- existing land parcels, with the allotment plots traced from the aerial photo
- the new parcel layout, with FAR, GSI and building heights

## Run it

Open `index.html` through a web server; opening the file directly won't work, because the page loads the JSON files. For example:

```
python -m http.server 8000
```

Then go to http://localhost:8000. On GitHub Pages, it runs as it is.

## Files

| File | Contents |
|---|---|
| `index.html` | The viewer (three.js, loaded from jsDelivr) |
| `buildings.json` | Existing buildings with heights |
| `context.json` | Site boundary, streets, sites, green areas, massing, labels |
| `trees.json` | Existing and proposed trees |
| `parcels.json` | Land parcels from the official register |
| `newparcels.json` | New parcel layout for the proposed housing |

## Data sources

- Buildings, streets, trees and green areas: © OpenStreetMap contributors, ODbL
- Land parcels (ALKIS): © GDI-Th, CC BY 4.0
