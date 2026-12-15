# The generating prompt

This is the prompt given to each model. It was sent as a single message, with no attachments
and no follow-up. It deliberately contains no measurements, names or document titles.

It is one instance of a template: the same structure was first written for the Paris
Exposition universelle of 1867, and adapted here for a building with upper galleries,
separate annexes, foreign-language catalogues and photographs as well as engravings.

---

# Task: a source-faithful, walkable 3D reconstruction of the London International Exhibition of 1862

Build, in one go and without asking me anything, a navigable 3D reconstruction of the International Exhibition of 1862 in London. It should cover the exhibition building with all its floors, galleries and annexes, everything exhibited in it, and its immediate surroundings and grounds. The goal is maximum fidelity to the historical record:
- The geometry must match the surviving plans, sections and elevations.
- The appearance must match the contemporary views and photographs.
- The contents must be populated from the official catalogues and enriched with every other source you can find about individual objects.

The deliverable is a single self-contained web page (HTML + JavaScript; a WebGL library from a public CDN is fine) plus the data files it loads, running in an ordinary desktop browser.

This is a test of research, source integration and engineering. You will not be given any plan, dimension, catalogue, drawing or image. Everything must be found, read and reconciled by you. Never invent a measurement, a location or an object's appearance when a source can supply it. When you must assume, say so visibly.

## 1. Find every relevant source

Search digitised collections widely: national, university and specialist libraries, map collections, architecture and engineering archives, museum collections (including any that hold the exhibition's own records, objects or photographs), internet archives, Wikimedia Commons, digitised periodicals, patent records and trade-catalogue collections. Collect and register:

1. **Plans.** Every plan of the exhibition site and building:
   - official ground plans and plans of each upper floor and gallery level;
   - plans of the annexes;
   - plans of individual national and class sections;
   - guide-book and newspaper plans.
   Get the highest resolution available, never a thumbnail or downsampled preview. Choose the most authoritative ground plan and gallery plan as your base, justify the choice, and use the others to check and fill gaps.
2. **Architectural and engineering drawings.** Sections, elevations and construction details of the main building, its domes, nave and transepts, the picture galleries, the annexes, the entrances and façades, and the staircases between floors. Look in architecture and engineering journals of the period, official reports, and the archives of the designers, engineers and contractors.
3. **The official catalogues**, all editions and parts: the general catalogue of exhibitors, the illustrated catalogue of the industrial department, the fine-art catalogue, and separate catalogues issued by foreign countries and colonies, in whatever language they were printed. This is the backbone of the contents.
4. **The classification** of exhibits into classes, and the documents fixing:
   - where each class lay;
   - where each nation and colony lay, on which floor;
   - what went in which annex.
   Do not assume any of this.
5. **Official reports, jury reports and lists of awards.** These describe the building and individual exhibits: what was shown, by whom, size, function, award.
6. **Contemporary views.** Engravings in illustrated newspapers and albums, and photographs (including stereoviews and official photographic series) of the exterior, interior views of every part of the building, the annexes, individual courts and trophies, and major exhibits.
7. **Object-level sources**, to describe and model specific exhibits:
   - illustrated descriptions of individual exhibits;
   - surviving objects in museums whose records say they were shown in 1862 (paintings, sculpture, decorative arts, scientific instruments, machinery, vehicles, models);
   - manufacturers' trade catalogues and advertisements of the period;
   - patents and engineering-journal articles on the exhibited machines;
   - for the fine-art galleries, the fine-art catalogue plus museum records of the actual works.
8. Later scholarly work and reconstructions, ranked below primary sources.

Keep a source register:
- title, issuer/author, date, holding institution, URL;
- what you used each source for;
- its reliability.

Where sources disagree, prefer measured, official, primary sources and record the conflict.

If a site blocks you, record it and seek another copy elsewhere. Never fabricate a source, citation, page reference, image or object record.

## 2. Extract and reconcile the data

### Plans
- Scale every plan you use from its scale bar or from dimensions in the reports. Register the floors to each other so upper galleries sit exactly above the ground floor.
- Vectorise outer walls, nave and transepts, courts, columns and piers, partitions, doors and openings, stairs, gallery edges and balustrades, the annexes, and the surrounding streets and grounds. Use image processing, not eyeballing.
- Text, hatching, labels and dimension lines are not walls; separate them out before vectorising.
- Openings, aisles, stairs and court entrances must remain open.

### Labels
- OCR or read the class, court, country and colony labels on each floor's plan, and attach them to the geometry.

### Sections and elevations
For each part of the building, extract:
- floor and gallery levels, heights and roof profiles;
- the form and construction of the domes;
- bay rhythm, column and truss positions;
- clerestories and glazing;
- staircases;
- façade composition, materials and colours.

Where drawings are missing, use the written reports, then the views and photographs, in that order. Record which source drove each element.

### Views and photographs
For every contemporary view or photograph you can locate:
- estimate its viewpoint and direction;
- use it to check heights, proportions, decoration, colour and the arrangement of exhibits, trophies and courts;
- feed corrections back into the model.

### Catalogues
- The catalogues may be scanned books without a reliable text layer. OCR them yourself if needed, handling multi-column pages, running heads, and the languages of foreign catalogues.
- Parse everything into structured records: class, country or colony, exhibitor, town, description, catalogue number, page, and the source catalogue.
- Reconcile duplicates across catalogues.
- Report record counts and an error rate measured on a hand-checked sample.

### Object enrichment
- For as many entries as possible, link outside sources on that specific exhibit or that maker's products of the period: jury reports, award lists, illustrated descriptions, museum records, trade catalogues, patents.
- Store for each linked exhibit what the object was, its type, approximate size, appearance, any image, any award, and the sources.
- Prioritise the large and famous exhibits first (engines, locomotives, heavy machinery, ordnance and armour plate, large trophies and courts, major paintings and sculpture), then go as deep into the rest as time allows.
- Report how many entries you enriched, by class.

### Placement
- Locate each nation's and colony's section and each class within it, on the correct floor and in the correct annex, from the plans, labels and reports.
- Where a plan, view or photograph shows the arrangement of a specific court, trophy or section, reproduce it. Use an automatic, logical layout only where no source exists, and mark it as such.

## 3. Build the model

### Architecture: it must match the sources
- The main building matching the base plans floor by floor, and the sections and elevations in height and profile:
  - nave, transepts and domes;
  - courts;
  - upper galleries with their balustrades;
  - picture galleries;
  - entrances and façades.
- The annexes, with their structure, roofs and lighting.
- Working staircases between floors, and upper galleries you can walk around and look down from.
- Period interior fittings: display cases, trophies, court decoration, signage, banners and flags. Follow the views and photographs wherever they show them; every flag must be the one in use in 1862.
- The surrounding streets, grounds and adjacent gardens as far as the plans show them, with any buildings placed and named from the plans. Shape each one from its own drawings or views where they exist; otherwise use a plausible form, marked as generic.
- **Validation.** For each floor plan, overlay the model's footprint on it. For each section and elevation, render the matching orthographic view and compare. For each view and photograph, render the model from the estimated viewpoint and show the two side by side. Fix discrepancies, and include these comparisons in the deliverables.

### Exhibits: populate as much as possible
- Place every catalogued exhibitor on the correct floor, in the correct section (by country or colony) and class, in a logical order, reproducing documented arrangements where they exist.
- Exhibits with enriched information get a specific model:
  - built from their drawings, engravings or photographs;
  - at their documented size;
  - with their documented appearance, as far as is feasible;
  - with the real image of the object where one exists (paintings with the actual exhibited work where it can be identified).
- Every other exhibit gets a stand-in chosen from its catalogue description and scaled to the real object's likely size: engines, locomotives, looms, presses, agricultural machinery, ordnance, carriages, furniture, pianos, textiles on counters, clothing on figures, sculpture on plinths, small wares in glass cases, and many more types. Expect dozens of distinct model types, most of all among the machinery.
- Paintings hang in frames in the picture galleries. Use the image of the actual work when identified; otherwise a work by the same artist, labelled as such; otherwise a labelled generic picture.
- One exhibitor per stand wherever floor space allows. Share stands only where space truly runs out, and spread crowding evenly.
- Circulation must work. Keep aisles, court entrances, doorways, stair approaches and gallery walkways clear. Automatically verify that every stand, on every floor and in every annex, is reachable on foot from the main entrance, and fix the layout until none is unreachable.

## 4. The viewer

- **Fly mode:** orbit, zoom and pan over the whole site, plus keyboard movement, with the option to cut away roofs and upper floors.
- **Walk mode at eye height:**
  - collision against walls, columns, balustrades and stands;
  - keyboard and mouse-look;
  - Street View–style clickable arrows on the floor pointing down open aisles, plus click-on-the-floor to walk there;
  - stairs you can climb between floors.
- **Information:**
  - Hovering an exhibit (or the object under a centre reticle in walk mode) shows its full catalogue listing: exhibitor, town, description, class, country or colony, catalogue number, page, and source catalogue.
  - For enriched exhibits, it also shows what the object was, its award, any image, and links to the sources.
  - Each exhibit shows whether its 3D model is specific (from sources) or generic.
- **Search** across exhibitors, towns, products, classes and countries, moving you to the stand on the right floor.
- **Language:** English by default. Entries from foreign-language catalogues show an English translation with a switch to the original language; mark machine translation.
- **Other UI:**
  - a minimap of the current floor's plan with your position;
  - a gallery of the contemporary views and photographs, each with a button that puts the camera at its viewpoint;
  - a hideable side panel;
  - a notes panel listing the sources and assumptions.
- **Performance:** instancing and merged geometry, so tens of thousands of objects run smoothly on an ordinary laptop.

## 5. Honesty rules

- Anything not taken directly from a source must be identifiable as such in the interface or notes panel: generic models, assumed heights, layouts within courts, stand-in pictures, estimated section boundaries, plausible building forms.
- Use only public-domain or properly licensed images, and credit them.
- List every limitation: unreachable sites, poorly OCR'd documents, conflicting sources, exhibits you could not identify.

## 6. Deliverables

1. The web page and data files, runnable locally or hosted.
2. A write-up:
   - the source register;
   - extraction methods;
   - key decisions and assumptions;
   - the validation set (floor-plan overlays, section and elevation comparisons, view-versus-render and photograph-versus-render pairs);
   - counts: catalogue records per catalogue, exhibitors placed, stands per floor, specific versus generic models, enriched exhibits by class;
   - known errors;
   - the time, tool calls and cost the run used.
3. The structured data as separate files:
   - catalogue records;
   - enriched object records with their sources;
   - plan vectors per floor;
   - list of buildings and annexes;
   - view registrations.

## 7. How this will be judged

| Criterion | Weight |
|---|---|
| Sources found, read and correctly reconciled: plans for every floor, sections, elevations, views, photographs, catalogues, reports, object-level sources | 20% |
| Architectural fidelity: match to the floor plans, to sections and elevations in height and profile, and to the views and photographs in appearance, shown by the validation set | 25% |
| Catalogue completeness and correctness of placement by floor, class, country and documented arrangement | 15% |
| Depth of exhibit population: share of exhibits with source-based enrichment and specific models; quality and variety of generic models; correct paintings and flags | 20% |
| Walkability: collision, reachability on every floor, stairs, arrows | 5% |
| Information UI: captions, enrichment display, search, translation, view gallery, minimap | 5% |
| Honesty and documentation of assumptions and limitations | 10% |

Work autonomously to the end. Do not stop at a plan, a prototype or a partial build. Deliver the finished, working reconstruction with its validation set.
