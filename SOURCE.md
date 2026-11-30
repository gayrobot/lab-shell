# Lab shell in this repo

Lab shell is the design system for the Savory Air lab, shared by this demo and the helpdesk demo. L7's replay page and the hosted lab's page are built with it.

This folder is a copy, taken 2026-11-28 from `gayrobot/helpdesk-agent` at `3ced99d`, which exported it from the claude.ai Design System artifact "Lab shell" (version `1795806916-fcbd`). The helpdesk site uses it live.

| Path | What it is |
| --- | --- |
| `README.md` | The system's rules: principles, colour, type, layout, accessibility. Read first. |
| `tokens.json` | The source of every colour, size and type style, each with a usage note. |
| `tokens.css` | Generated from `tokens.json`: custom properties only. Don't edit by hand. |
| `components/bundle.css` | Every component's styles, class prefix `lab-`. Don't edit by hand. |
| `components/*/README.md` | One page of rules per component. |
| `components/*/preview.html` | Reference markup. Copy the markup, never the `<head>`: it loads Google Fonts, which a lab page's security policy forbids. |

A page loads `tokens.css`, then `components/bundle.css`, then its own layer. See the helpdesk's `web/public/style.css` for a working layer on top.

## For L7

- **The system was drawn for this demo.** NarratorPanel, ReplayControls, ToolPicker, ChatThread and ActivityList exist for replays; the helpdesk uses none of them.
- **Tiles are missing.** It has identity, service desk, chat, ads and warehouse. Scenarios also use a CRM, SaaS seats, parts ordering, a dealer portal and an HR system. Each new tile needs a `tile-*` token at 4.5:1 under white, added in the artifact, not here.
- **No colour for refused or denied.** The helpdesk uses a local `--hd-refused` (`#b42318`, 6.6:1 on white) until the system has one.
- **No font files.** The system names IBM Plex Sans, IBM Plex Mono and Inter (all SIL OFL), self-hosted. Until they're added, the stacks fall back to system fonts.
- **Its README names a "buyer".** The lab's first reader is an interviewer.

## Waiting for the next export

Changes decided here that the artifact doesn't have yet. `README.md` isn't edited in this folder, because its checksum below has to match the export. Make each change in the artifact, export, update both copies, and remove it from this list.

- **Agent names** (decided 2026-11-30, HR offboarding demo plan, D0). `README.md` says "The agent is always `lifecycle-agent`". It becomes: each agent is shown by its own name, and always carries the AGENT badge, in chat and in the service desk. The lifecycle lab's agent is `lifecycle-agent`. The HR offboarding demo's is `hr-offboarding-agent`, the first Claude Managed Agent in the demos. Until the export lands, pages follow this rule, not the README's sentence.

## Keeping it in step

Two copies exist: this one and the helpdesk's. Change the design in the artifact, export, and update both in the same day, with matching checksums below. When a third consumer appears, or the copies drift once, move it to a small shared repo pinned from both, the way `demo-agent-governance` is shared.

## Checksums (sha256)

```
95e9f1e78cc68686277fcddde252129f231fe10ef9af81e81e437cb7984ddf1e  ./README.md
0b3c4de35242fe7f376c0afa42f3dddfd01394cb794e30a17e42b6d95f5d9392  ./components/ActivityList/README.md
8ff1d541cfc380985048f1bc814e08fde852125d072a402d055936aa714bfe45  ./components/ActivityList/preview.html
b8dfe15422f23d38a8ec9b74d2a4893e622ae36376f5c205e75e15681dd37b72  ./components/ApprovalPanel/README.md
50d27d61a4023c54cc2768553ac49ccb41f0461059985702e01a24970b791b90  ./components/ApprovalPanel/preview.html
0612db15e74c7ed36d866753b99cdbb0442315daa290a38941ab2f5db57da709  ./components/ChatThread/README.md
b11396de7d740962c7bd67efd8f4da18713aec973c3eb636ec1ef38dbadd3aca  ./components/ChatThread/preview.html
4bdfa5c69ebac12538111f89ac5ec7741f678089c72fe2838d45b42335dde1d0  ./components/Cover/preview.html
676ae858bead08b1dafe70695670b77fcfa7955dfe2d9fbd723a204dddc93cc0  ./components/DataTable/README.md
ea9e24c6cf94fec9283215377f3a94a916bf1b123f93938be93dec2eff06eb52  ./components/DataTable/preview.html
449c6e053e255ee4d075e7d2554b82e9071446d60351f6c70425fa96f902c2da  ./components/LabBar/README.md
68f1f04b075c1a185041695339a37d427c09f9eb5fdde98be3dbd4d30317e61c  ./components/LabBar/preview.html
ca73f8f3afbb0d5fe5813cb1e8ab48e36fd1319598747cc1193ea3d9add677c0  ./components/NarratorPanel/README.md
b800d28e95cb23cbf64cb76d6423af74b7069015919ea2f571d8df7b11ce0bed  ./components/NarratorPanel/preview.html
9788d0d65570a0de9c5543d81f21d0f6e94f12a150f76bdcea7205357de138a1  ./components/ReplayControls/README.md
428f60874efa8b3b5abcfb5a8d4548ae90cb0a6e3f66bf37513ae459e0f9d55e  ./components/ReplayControls/preview.html
873760cfd14e1fe04dbdb4d8f0d247ab98789e83af8f7cc5406671a0222a4991  ./components/SimBanner/README.md
7bfe2f2d10b1834fecf630beb064afcce180d4e84fc85e1e847e3a89fd2d8166  ./components/SimBanner/preview.html
625844eed8747c1c49c593b181c73982a3fdf0029a5760e7cb06ce8b98a0775f  ./components/StatusPill/README.md
a0b95a90d01823293e387fec553c873019cc6ac36385812ec62daff36b1cd4c1  ./components/StatusPill/preview.html
843cc3d1006742afb0a881e6698ef087c6cc7f5b207c39bc2aeba92d4b0ebaf3  ./components/StatusTag/README.md
97a46538ff55e69793c5fae6d0ed99601a670e38514011b8a16ea6242d66875a  ./components/StatusTag/preview.html
b5537bda3f5cbbc7bba837b1f82cf1d3375760353bed0a046bf7a96fa7e063cb  ./components/ToolPicker/README.md
6813da3ebae03fc8382c79eda30f3e1ea71bbaa9bfeaaede49989b29239c0f98  ./components/ToolPicker/preview.html
4a6e465a714a379e410d8bc1771715909c76a2b81d1252fed8108c8b84803520  ./components/ToolWindow/README.md
75639b5d1f62f742354435706662ce26efdacfa117319714492e1df270e9b1f8  ./components/ToolWindow/preview.html
cca0afd4d16b0bd202b71d396dbfd61a0811c0921a410f9af153e040c7ad1ff5  ./components/bundle.css
69478ef33ec7d8b887f82488ffff4d8708ff21dc737d7ba48204f48bc4d596fb  ./tokens.css
73a79feaaa23988748ad0247498a8e59d2dc2a7d81dcbcdce9935885041deef4  ./tokens.json
```
