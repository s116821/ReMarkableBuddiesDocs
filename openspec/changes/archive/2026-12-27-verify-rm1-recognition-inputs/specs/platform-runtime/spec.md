## ADDED Requirements

### Requirement: First-generation local recognition preparation
The RM1 development preflight SHALL prepare the initial Reader and default shared Reader/Writer recognition inputs locally before reporting a successful saved snapshot or physical release. It SHALL retain all preflight source and input checks around the preparation and SHALL neither construct a provider nor submit a request, read credentials, persist page data or perform an export.

#### Scenario: Both initial routes accept the saved portrait page
- **WHEN** a guarded RM1 portrait Blank scene is successfully rendered
- **THEN** the preflight SHALL use the ordinary Blank image preparation to derive one 768 by 1024 overview followed by three overlapping 1404 by 748 detail strips in top-to-bottom order.
- **AND** each local receiver SHALL require exactly one reset, its matching prompt and those same four encoded images in order, without history or additional content.
- **AND** the fixed result SHALL identify both prepared routes and the view count without returning content, selection identifiers or a recognition result.

#### Scenario: Reject incomplete preparation
- **WHEN** any view is absent or malformed, request content is missing, reordered or unexpected, execution is requested, or an existing source or input guard fails
- **THEN** no successful observation SHALL be returned and no external request SHALL be made.
