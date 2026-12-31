# Release notes

<!-- do not remove -->

## 0.0.62

### Breaking Changes

- Select and edit messages directly on Dialog ([#93](https://github.com/AnswerDotAI/aidialog/pull/93)), thanks to [@jph00](https://github.com/jph00)


## 0.0.61

### Bug Fixes

- Keep attachments with their references when splitting messages ([#92](https://github.com/AnswerDotAI/aidialog/pull/92)), thanks to [@jph00](https://github.com/jph00)


## 0.0.60

### New Features

- Find indented note headings by title and pass message options by keyword ([#91](https://github.com/AnswerDotAI/aidialog/pull/91)), thanks to [@jph00](https://github.com/jph00)


## 0.0.59

### New Features

- Convert Responses content blocks to message parts without fetching media ([#90](https://github.com/AnswerDotAI/aidialog/pull/90)), thanks to [@jph00](https://github.com/jph00)


## 0.0.58

### Breaking Changes

- Remove automatic modification-time tracking and safe_mtime ([#89](https://github.com/AnswerDotAI/aidialog/pull/89)), thanks to [@jph00](https://github.com/jph00)


## 0.0.57

### Bug Fixes

- Keep messages in place when a move has an invalid destination ([#88](https://github.com/AnswerDotAI/aidialog/pull/88)), thanks to [@jph00](https://github.com/jph00)


## 0.0.56

### Bug Fixes

- Resolve message ID prefixes when inserting messages and prevent generated ID collisions ([#87](https://github.com/AnswerDotAI/aidialog/pull/87)), thanks to [@jph00](https://github.com/jph00)


## 0.0.55

### Bug Fixes

- Preserve empty tool results and recognize result fences at end of input ([#86](https://github.com/AnswerDotAI/aidialog/pull/86)), thanks to [@jph00](https://github.com/jph00)


## 0.0.54

### Bug Fixes

- Fix validation and simplify notebook loading ([#85](https://github.com/AnswerDotAI/aidialog/pull/85)), thanks to [@jph00](https://github.com/jph00)


## 0.0.53

### Bug Fixes

- Preserve attachments when notebook cells share an ID ([#84](https://github.com/AnswerDotAI/aidialog/pull/84)), thanks to [@jph00](https://github.com/jph00)


## 0.0.52

### Bug Fixes

- Keep empty server tool results in their original position ([#83](https://github.com/AnswerDotAI/aidialog/pull/83)), thanks to [@jph00](https://github.com/jph00)


## 0.0.51

### Bug Fixes

- Honor false flags in notebook magics and reject invalid message splits ([#82](https://github.com/AnswerDotAI/aidialog/pull/82)), thanks to [@jph00](https://github.com/jph00)


## 0.0.50

### Bug Fixes

- Preserve final newlines and return printed lines from message edits ([#81](https://github.com/AnswerDotAI/aidialog/pull/81)), thanks to [@jph00](https://github.com/jph00)


## 0.0.49

### Bug Fixes

- Fix message filtering and splitting ([#80](https://github.com/AnswerDotAI/aidialog/pull/80)), thanks to [@jph00](https://github.com/jph00)


## 0.0.48

### Bug Fixes

- Fix false-valued exceptions and terminal-timeout handling in dialog execution ([#79](https://github.com/AnswerDotAI/aidialog/pull/79)), thanks to [@jph00](https://github.com/jph00)


## 0.0.47

### New Features

- Consolidate Message.add_output on apply_out_msg and use ContextVar capture in %nbrun ([#78](https://github.com/AnswerDotAI/aidialog/pull/78)), thanks to [@jph00](https://github.com/jph00)


## 0.0.46

### New Features

- Record notebook writes to EDIT_JOURNAL via fastcore.nbio.record_nb_edit ([#77](https://github.com/AnswerDotAI/aidialog/pull/77)), thanks to [@jph00](https://github.com/jph00)


## 0.0.45

### Bugs Squashed

- fix py311 f str ([#75](https://github.com/AnswerDotAI/aidialog/issues/75))


## 0.0.44

### New Features

- Render SVG outputs as base64 data-URI images when html1st=False ([#74](https://github.com/AnswerDotAI/aidialog/issues/74))


## 0.0.43

### New Features

- Add `add_msgs` and `execute_dlg`, support dict/Message in `mk_message`(s), promote `meta_attrs` in update, and re-export core symbols ([#73](https://github.com/AnswerDotAI/aidialog/issues/73))
- Add `ansi_html` option to `render_md` ([#18](https://github.com/AnswerDotAI/aidialog/pull/18)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 0.0.42

### New Features

- Drop `is_ai_res` metadata from prompt outputs; `ai_res` now reads first Markdown output via `get_output_mds`, moved next to `prompt_output` ([#70](https://github.com/AnswerDotAI/aidialog/issues/70))


## 0.0.41

### New Features

- Preserve full-text exemption when joining Part lists in `tool_text` by wrapping combined text and media tags in 𝍁 markers ([#69](https://github.com/AnswerDotAI/aidialog/issues/69))


## 0.0.40

### New Features

- Move Message.split and `_atts_for` from dlgskill into the core dialog module ([#68](https://github.com/AnswerDotAI/aidialog/issues/68))


## 0.0.39

### New Features

- Move hist/fmt2hist/dlg2md/`fmt_tools` to aihist; preserve `execution_count` and output metadata; add `raw_api`, ToolResponse mimebundle, `resp_part` ([#67](https://github.com/AnswerDotAI/aidialog/issues/67))
- Support nbdev directives ([#55](https://github.com/AnswerDotAI/aidialog/pull/55)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 0.0.37

### New Features

- Add ids= filter to Dialog.view, allow maxlen=None for unlimited previews, and reject live Dialog objects in `view_msgs` ([#66](https://github.com/AnswerDotAI/aidialog/issues/66))


## 0.0.36

### New Features

- Move dlgskill magic and execute details into docstrings, trimming the skill summary; default `find_msgs` context to 0 when before/after given ([#65](https://github.com/AnswerDotAI/aidialog/issues/65))


## 0.0.35

### New Features

- Remove #ai markdown link media support from hist: drop `media_path`, `media_extra`, and static media resolution ([#64](https://github.com/AnswerDotAI/aidialog/issues/64))
- Simplify legacy tool/usage envelope parsing: drop unreleased ::: syntax, make markdown=1 attribute optional in details tags ([#62](https://github.com/AnswerDotAI/aidialog/issues/62))


## 0.0.34

### New Features

- Split Dialog into BaseDialog plus dlg-owning Dialog; return live FoundMsgs from file `find_msgs`; `only_exp`/`only_err` accept tristate ([#61](https://github.com/AnswerDotAI/aidialog/issues/61))


## 0.0.33

### New Features

- Drop the full text size from truncated previews, keeping only the trailing missing-character count ([#60](https://github.com/AnswerDotAI/aidialog/issues/60))


## 0.0.32

### New Features

- Allow messages to be converted, exported, split, and resolve media without a dialog; add msgs2py and msgs2ipynb helpers ([#59](https://github.com/AnswerDotAI/aidialog/issues/59))


## 0.0.31

### New Features

- Rewrite docstrings and narrative docs across aidialog modules for clearer ([#58](https://github.com/AnswerDotAI/aidialog/issues/58))


## 0.0.30

### New Features

- Message previews show node size and missing count separately ([#57](https://github.com/AnswerDotAI/aidialog/pull/57)), thanks to [@jph00](https://github.com/jph00)


## 0.0.29

### New Features

- `set_dlg`: expand ~ and resolve fname to an absolute path so the current dialog is unaffected by later directory changes ([#53](https://github.com/AnswerDotAI/aidialog/issues/53))

### Bugs Squashed

- avoid mutation ([#54](https://github.com/AnswerDotAI/aidialog/issues/54))


## 0.0.28

### New Features

- Condense the dialog pyskill and make its workflow self-contained ([#52](https://github.com/AnswerDotAI/aidialog/pull/52)), thanks to [@jph00](https://github.com/jph00)


## 0.0.27

### New Features

- MdStr marks a tool result as markdown ([#51](https://github.com/AnswerDotAI/aidialog/pull/51)), thanks to [@jph00](https://github.com/jph00)


## 0.0.26

### New Features

- Add `msg2dict` and `dict2msg` ([#50](https://github.com/AnswerDotAI/aidialog/pull/50)), thanks to [@jph00](https://github.com/jph00)


## 0.0.25

### New Features

- Render a server tool call's `text` as its result ([#49](https://github.com/AnswerDotAI/aidialog/pull/49)), thanks to [@jph00](https://github.com/jph00)


## 0.0.24

### New Features

- Carry a provider's raw message on `Msg`, keep server tool calls as ordinary pairs, and count PDF pages without pypdf ([#48](https://github.com/AnswerDotAI/aidialog/pull/48)), thanks to [@jph00](https://github.com/jph00)


## 0.0.23

### New Features

- Add kernel-free dialog navigation and editing commands ([#46](https://github.com/AnswerDotAI/aidialog/pull/46)), thanks to [@jph00](https://github.com/jph00)
- Add start_line and end_line params to lnhashview and lnhashview_msg ([#44](https://github.com/AnswerDotAI/aidialog/issues/44))
- Serialize prompts as code cells with %%prompt and output-stored replies; home code-cell attachments in nb metadata ([#43](https://github.com/AnswerDotAI/aidialog/issues/43))

### Bugs Squashed

- Attachment references accept any attachment id ([#47](https://github.com/AnswerDotAI/aidialog/pull/47)), thanks to [@jph00](https://github.com/jph00)


## 0.0.22

### New Features

- Inline message attachments as base64 data URIs in msg2md so projected Markdown is self-contained ([#41](https://github.com/AnswerDotAI/aidialog/issues/41))
- Add `start_line`/`end_line` params to `view_msgs` for viewing message line ranges ([#40](https://github.com/AnswerDotAI/aidialog/issues/40))


## 0.0.21

### New Features

- Replace Message.dlg weakref with plain attribute, excluding it from field lists and copies via `__skip__` ([#39](https://github.com/AnswerDotAI/aidialog/issues/39))
- Raise FileNotFoundError when a dlg= path cannot be read, instead of silently returning None ([#38](https://github.com/AnswerDotAI/aidialog/issues/38))


## 0.0.20

### New Features

- Use ¶ instead of \n escapes in preview lines, collapsing blank-line runs ([#37](https://github.com/AnswerDotAI/aidialog/issues/37))


## 0.0.19

### New Features

- Add current-message anchor for `add_msg`, dlg class in `set_dlg`, MAXLEN 180, strict update field checks, no-mutate output serialization ([#36](https://github.com/AnswerDotAI/aidialog/issues/36))


## 0.0.18

### New Features

- Make Dialog/Message.execute sync, track file mtime via new `safe_mtime` in read/`write_ipynb` ([#35](https://github.com/AnswerDotAI/aidialog/issues/35))


## 0.0.17

### New Features

- Replace nbrun `skip_noeval` with `ignore_eval`: eval cascade filtering now always on for bulk runs ([#34](https://github.com/AnswerDotAI/aidialog/issues/34))
- Simplify Message rich repr: use preview line instead of summary with details block ([#33](https://github.com/AnswerDotAI/aidialog/issues/33))


## 0.0.16

### New Features

- Move XML views, cell props, and dialog running into dialog.py; rename Dialog.run/Message.run to execute ([#32](https://github.com/AnswerDotAI/aidialog/issues/32))


## 0.0.15

### New Features

- Add Message.directive and Message.`has_directive` accessors for querying directives ([#31](https://github.com/AnswerDotAI/aidialog/issues/31))


## 0.0.14

### New Features

- Add `export_filter` and weave options to dlg2md for document exports; fix run/nbrun to only treat selection flags as selectors ([#30](https://github.com/AnswerDotAI/aidialog/issues/30))
- Add Dialog.run/Message.run to execute code messages on a CaptureShell with RunResult status report; bare %nbrun now runs all cells ([#29](https://github.com/AnswerDotAI/aidialog/issues/29))


## 0.0.13

### New Features

- nbrun: run cells via fastcore.nbio.`run_cell`, capture stderr, stop without re-raising on error ([#28](https://github.com/AnswerDotAI/aidialog/issues/28))


## 0.0.12

### New Features

- Add Message.`cell_type`/source and Dialog.cells properties so dialogs duck-type as notebooks; `to_cell` now uses them ([#27](https://github.com/AnswerDotAI/aidialog/issues/27))


## 0.0.11

### New Features

- Add reply2chat to convert a stored reply to chat messages, and a plain flag on dlg2hist/dlg2chat to skip the serving envelope ([#26](https://github.com/AnswerDotAI/aidialog/issues/26))


## 0.0.10

### New Features

- Replace dataclasses with BasicRepr/`store_attr` in `msg_parts`; move Completion, `mk_msg`, `mk_msgs` from fastllm ([#25](https://github.com/AnswerDotAI/aidialog/issues/25))
- clarify that dlg path expands ~ in docstrings ([#24](https://github.com/AnswerDotAI/aidialog/pull/24)), thanks to [@ncoop57](https://github.com/ncoop57)


## 0.0.9

### New Features

- nbrun: only display output of cells named by id, add `show` flag to force display ([#23](https://github.com/AnswerDotAI/aidialog/issues/23))
- chat2dlg: deterministic message ids from meta uid or turn position, allow transcripts starting mid-conversation; move summary to dialog ([#22](https://github.com/AnswerDotAI/aidialog/issues/22))


## 0.0.8

### New Features

- Part subclasses replace Part/ToolCall, id-indexed find results with context marks, and new `update_msg` transaction ([#21](https://github.com/AnswerDotAI/aidialog/issues/21))
- Export `mk_content`, `mk_result_fence`, `split_fence_msgs` and `trunc_str` publicly; add `extract_fence_call`, Part.formatted, and showthink/pending-tool rendering in hist2fmt ([#20](https://github.com/AnswerDotAI/aidialog/issues/20))
- Add `is_nameerr` helper to hist for detecting NameError results from `eval_exprs` ([#19](https://github.com/AnswerDotAI/aidialog/issues/19))


## 0.0.7

### New Features

- Move prompt envelope, sigil refs, variables, and #ai static media into aidialog core; bump context image budget to 768px ([#17](https://github.com/AnswerDotAI/aidialog/issues/17))
- Resize images for LLM context and pick one image per output, via shared `output_parts`/`merge_media` helpers ([#13](https://github.com/AnswerDotAI/aidialog/issues/13))
- Move `join_out`/`output_from_msg` to fastcore.nbio, add `render_md` output-to-markdown renderer, and add %nbrun line magic ([#12](https://github.com/AnswerDotAI/aidialog/issues/12))
- Support nbdev meta directives: `export=` in `add_msg`/`mk_message`, `[export]` in previews, and directive attrs in XML views ([#11](https://github.com/AnswerDotAI/aidialog/issues/11))
- `url_mime`: use server Content-Type as fallback before byte sniffing ([#10](https://github.com/AnswerDotAI/aidialog/issues/10))


## 0.0.6

### New Features

- Add SVG mime type and ensure `url_mime` falls back to default when sniffing fails ([#9](https://github.com/AnswerDotAI/aidialog/issues/9))


## 0.0.5

### New Features

- Add hist module with dialog↔chat history conversions, migrated from llmsurgery ([#7](https://github.com/AnswerDotAI/aidialog/issues/7))

### Bugs Squashed

- Add ToolResponse, moved from fastllm ([#8](https://github.com/AnswerDotAI/aidialog/pull/8)), thanks to [@curtis-allan](https://github.com/curtis-allan)


## 0.0.4

### New Features

- Show a prompt reply on its own preview line, with size hints for truncated content ([#6](https://github.com/AnswerDotAI/aidialog/issues/6))
- Split export state into a read-only merged `exported` and a host-owned `meta_exported` switch ([#5](https://github.com/AnswerDotAI/aidialog/pull/5)), thanks to [@jph00](https://github.com/jph00)


## 0.0.3

### New Features

- Add the `msg_parts` message model and `msg2md`/`dlg2md` Markdown rendering ([#4](https://github.com/AnswerDotAI/aidialog/pull/4)), thanks to [@jph00](https://github.com/jph00)
- Add folded-display rendering for tool calls and token usage blocks ([#3](https://github.com/AnswerDotAI/aidialog/issues/3))


## 0.0.2

### New Features

- Move .hist and .compact back to llmsurgery, consolidating other functions into .dialog and replacing nbformat with fastcore.nbio ([#2](https://github.com/AnswerDotAI/aidialog/issues/2))


## 0.0.1

### New Features

- Migrate from llmsurgery ([#1](https://github.com/AnswerDotAI/aidialog/issues/1))
