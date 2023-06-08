This is a temporary page to help me track progress on some of the turn-the-handle parts of BeerJSON.



| Model Class   | Properties etc | DB new columns | DB mapping | BeerXML mapping | BeerJSON mapping | UI (Editor) | Optional Existing |
| ------------- | -------------- | -------------- | ---------- | --------------- | ---------------- | ----------- | ----------------- |
| BrewNote      |
| Equipment     |
| Hop           |  Done †        | Done           | Done       | Done            | Done             | Done        |
| Fermentable   |  Done          | Done           | Done       | Done            | Done             | Done        |
| Instruction   |
| Inventory     |
| Mash          |
| MashStep      |
| Misc          |  Done          | Done           | Done       | Done            | Done             | Done        |
| Recipe        |
| Salt          |
| Style         |  Done          | Done           | Done       | Done            | Done             | Done        | Done              |
| Water         |
| Yeast         |  Done          | Done           | Done       | Done            | Done             | Done        | Done              |

### Notes
* "Optional Existing" means make existing required parameters optional when they are already optional in BeerXML

† Still need to extend Hop::amount_kg so we can cope with volumes for extract etc
