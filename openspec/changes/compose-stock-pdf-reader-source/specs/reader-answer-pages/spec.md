## ADDED Requirements

### Requirement: Stock Reader source on an admitted original PDF page

The stock Reader SHALL retain the original PDF mapping and saved handwriting for an admitted original PDF page and SHALL open the confirmed adjacent conversation before sending the combined source image for recognition. It SHALL preserve the imported PDF and its annotations.

#### Scenario: Printed expression with saved handwriting

- **WHEN** the user starts a Reader request on an admitted original PDF page with an adjacent bound conversation or a supported new-page operation
- **THEN** Buddy opens the confirmed conversation before model dispatch and supplies the printed page and saved handwriting in the same source coordinates.

#### Scenario: PDF source layout or mapping is unsupported

- **WHEN** a stock PDF page has an ambiguous redirect or its printed-to-ink layout cannot be established
- **THEN** Buddy refuses recognition from that source without substituting another page or treating the handwriting as the entire PDF.
