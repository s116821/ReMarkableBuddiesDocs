# Inspect Buddy storage in Manager

Connect the tablet by USB and read its status. Open **Data → Storage**.
Choose a **Storage task**, then press the corresponding button. The browser
and desktop apps use the same report parser.

| Storage task | Button | Coverage |
| --- | --- | --- |
| Inspect storage | **Inspect stored data including notebooks** | Report 3 covers formats 1 through 4 and ordinary format 6 notebooks with verified source records. |
| Earlier storage inventory | **Inspect owned data** | Reports 1 and 2 cover earlier stores through format 3. |

The report version describes the reply. The generation format describes the
stored data. For example, a handwritten question can leave a format 6 notebook.
A compatible preview of Manager can show its disk use in a version 3 report.

## Read the result

- **Complete** gives the apparent file length for each owned path. Notebook
  metadata is already included in the total. Adding it again would count the
  same bytes twice. The total does not say how much space you can reclaim.
- **Busy** means another operation owns the store. Inspection leaves that
  operation running.
- **Partial**, **Unavailable** or **Unsupported** means the complete size is
  unknown. An older installation, interrupted preparation, shared generation
  or restored history can prevent a complete notebook report. Manager never
  substitutes zero or silently tries the other command.

A disconnect, a new tablet read or a changed boot invalidates the result.
Inspection neither starts nor stops Buddy. It reads no native documents or
provider credentials and cannot authorize cleanup, restore or export.

See the [command-line guide](owned-data-inspection.md) for both tablet commands
and the [Manager guide](https://github.com/s116821/ReMarkableBuddiesManager/blob/e9becb8ab13997b7dcb1bfcc8ba099698e65ef04/docs/owned-data-inspection.md#stored-data-including-notebooks)
for the wired Linux and Windows integrations. macOS is unsupported. The
[tablet report](https://github.com/s116821/ReMarkableBuddies/blob/508cf18e057e6acfaee0a77e63c0259ad6dbeea1/docs/reference/owned-data-inspection-v3.md)
and [Manager requirements](../openspec/specs/manager-owned-data-inspection/spec.md)
describe the preview. A supported report alone cannot verify a physical USB connection.
