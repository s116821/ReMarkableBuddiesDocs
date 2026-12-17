## 1. Delivery

- [x] 1.1 Package the pinned Qt development bundle separately from the legacy default.
- [x] 1.2 Bind startup and restoration to the matching editor, platform and companion.
- [x] 1.3 Launch the approved plugin in the supervised editor and reuse installed Reader.
- [x] 1.4 Check package and startup behavior through hosted CI and record hardware status.

[Buddy checks](https://github.com/s116821/ReMarkableBuddies/actions/runs/50074233436/job/154377762170)
passed on the combined preview, including the installed profile selection,
mixed-component refusals and composed Reader scenario. [OpenSDK v0.12.0](https://github.com/s116821/ReMarkableOpenSDK/releases/tag/v0.12.0)
contains the plugin source and the [hosted Qt check](https://github.com/s116821/ReMarkableOpenSDK/actions/runs/50073332595/job/154374443058).
These checks cover an owned editor and the consumer independently. The signed
preview still needs a physical insertion, selection and visible answer on RM2.
