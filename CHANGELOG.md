# Changelog

## 0.5.1 — 2026-12-08

- **Manifests signed by the VComp notary verify again.** Their evidence gives
  its `type` as an array (`["VCompTpmEvidenceV1"]`), which crashed
  eqty-manifest's TPM binding check, so `summary.py` and `report.py` printed no
  verification for any manifest with a TPM quote and exited 1. Both evidence
  lookups now accept a string or an array
  ([#2](https://github.com/eqtylab/eqty-skills/issues/2)).
- **A crashing hardware verifier reads *not checked*, not *failed*.**
  `summary.py` and `report.py` now print "hardware evidence not checked" with
  the error, still show the rest of the verification, and exit 2.

## 0.5.0 — 2026-10-27

- **eqty-explorer no longer includes the chain-of-trust view.** The `trust`
  command, the side pane and the pinned build of the chain-of-trust app
  (`eqty-explorer/trust/`) are removed, along with its NOTICE entry. For a
  question about where a step ran, the agent now shows that machine's steps and
  selects one, whose sidebar names the machine it was executed on; answers
  still quote eqty-manifest's summary block. The page now frames nothing, and its
  content security policy says so (`frame-src 'none'`).

## 0.4.2 — 2026-10-23

- **Component and state attestations can be verified offline.** eqty-manifest
  now also carries pinned copies of EQTY's
  `https://ns.eqtylab.io/vc/component-attestation/v1` and
  `https://ns.eqtylab.io/vc/state-attestation/v1` contexts, next to
  `identity-attestation/v1`. eqty-sdk does not include them, so a manifest that
  did not embed them read *not checked*. Each copy is used only when it matches
  its recorded hash; a context the manifest embeds still takes precedence.

## 0.4.1 — 2026-10-22

- **Identity attestations verify again.** They name EQTY's
  `https://ns.eqtylab.io/vc/identity-attestation/v1` context, which manifests do
  not embed and eqty-sdk does not include, so 0.4.0 reported genuine ones as
  failed (`unresolved_context`). eqty-manifest now carries a pinned copy (the
  same one eqty-explorer uses), used only when it matches its recorded hash; a
  context the manifest embeds still takes precedence.
- **A context nobody carries reads *not checked*, not failed.** Contexts are
  never fetched, so the check could not run. Every other reason the SDK gives
  is still a failure.

## 0.4.0 — 2026-10-22

- **eqty-manifest judges each credential at its time of use**, with
  `verify_vc_detailed` from eqty-sdk 2.5.0. The time is the subject statement's
  `timestamp`, which the credential's signature covers; else the registration's
  own `timestamp`; else now. `verify_credentials.py --at <time>` checks every
  credential at one time instead.
  - **Expired now, valid when used, verifies.** A note under the Summary rows
    says it has since expired; for an identity credential, also that it was in
    force when used. Before, an expired credential read *not checked*.
  - **Used outside its validity period fails** (`used_outside_validity`), after
    its signature is checked inside the period, so an edited validity period
    fails as `invalid_signature`.
  - **Every reason the SDK gives is a failure**, shown as is (`invalid_signature`,
    `unsupported_suite`, `unresolved_context`, `unresolved_key`, …): an altered
    credential can produce any of them. The skill no longer guesses reasons from
    the credential's fields. Only a DID that needs the network still reads
    *not checked*.
  - **Credentials with `issuanceDate`** can only be judged at the current time;
    the summary counts them in one note.
- **Requires eqty-sdk 2.5.0 or later.** `uv run` picks it up; with pip, upgrade
  with `pip install -U -r plugins/eqty-skills/eqty-manifest/requirements.txt`.

## 0.3.0 — 2026-10-21

- **eqty-explorer** — a new skill that shows a manifest's lineage graph in the
  browser and drives it while the agent answers. Ask *"show me the graph"*, or say
  yes when an `eqty-manifest` answer offers it. The agent shows only the nodes an
  answer is about, filters by type, signer, metadata or date, selects a node, and
  opens a machine's chain of trust. A node you click, or a query you type into the
  explorer, becomes a question it answers.
  - **Answers still come from `eqty-manifest`.** The picture illustrates them and
    is never evidence; trust claims quote its summary block.
  - **The manifest stays on your machine.** `explorer.py serve` runs a local server
    on 127.0.0.1. The page loads the published lineage explorer (`@eqtylab/explorer`
    0.19.0, from jsDelivr, pinned by version and hash) and a pinned copy of the
    chain-of-trust app, served on its own local origin. Both run under a content
    security policy that lets them connect only to where their code comes from, and
    the one credential context the explorer fetches is answered by a service worker
    from a pinned copy. The agent asks before opening the browser.
  - **Codex's sandbox:** only `serve` needs approval; the other commands reach the
    server through files in the temp directory.
  - `eqty-manifest` is unchanged and works without it.

## 0.2.10 — 2026-10-20

- **eqty-instrument** — the Mode 1 handler packages are on public PyPI:
  `eqty-lineage-langchain` from 0.2.5 and `eqty-lineage-deepagents` from 0.2.1.
  A patch now adds the handler to the repo's dependency file with that lower bound,
  next to `eqty_sdk==<version>`, and the Mode 1 review checklist checks both lines.
  Before, the skill said the handlers came only from EQTY's private index and gave
  no rule for their line, so a patch could add a bare name that failed to install
  outside EQTY. The matching limitation is gone from `LIMITATIONS.md`.

## 0.2.9 — 2026-10-13

- **eqty-instrument** — a model, checkpoint, adapter or `save_to_disk` dataset
  directory is registered once as a collection (`from_path(dir)`), not as one
  Model node per file. Per-file hashing gave one manifest a 12-node model group
  and picked up Hugging Face download receipts. `eqtysdk.md` gains §3.8 on when
  a directory is one asset, and the recipes now hash the HF snapshot directory
  (`config._commit_hash` is gone in transformers 5). There are new `model-dir`
  and `hf-dataset-on-disk` recipes.
- **eqty-manifest** — iroh collections whose files are not all embedded are
  now read. Before, such a collection was skipped: its names blob was reported
  as an orphan and its files were never reported as missing. Each file with no
  blob is now a missing pre-image, named by its file name in the summary and
  the HTML report. A file shared by two collections counts once.
  `StorageRegistration.storedOn` is followed when it is a CID, so storage
  locations are no longer reported as orphans.

## 0.2.8 — 2026-10-07

- **eqty-manifest** — AMD SEV-SNP trust anchors now include ARK-Genoa,
  ARK-Turin and ARK-Venice as well as ARK-Milan. The new roots are pinned
  from AMD's KDS with their sources
  and checksums recorded. Reports and certificate chains must still pass their
  signature checks and match a bundled vendor pin. TPM quotes bound through a
  verified Genoa report can also establish their hardware and DID bindings.
  Turin and Venice certificate trust paths have offline regression tests;
  genuine SNP reports from those generations are not yet in the test corpus.

## 0.2.7 — 2026-10-06

- **eqty-instrument** — the CFG agent audit catches more ways of running code.
  `./x` now counts as a command after a backtick, a newline or a brace group
  (`{ ./x; }`), and behind a launcher such as `xargs`, `exec` or `env`
  (`xargs -n1 ./x`, `env A=1 ./x`, `exec python3 x`). Before, these ran the
  target without failing the run. `./x` given as an argument and globs such as
  `**/x.py` still pass.

## 0.2.6 — 2026-10-06

- **eqty-instrument** — under Codex, the CFG agents no longer see your own
  skills: Codex also loads skills from `~/.agents/skills`, so they now run with
  an empty `HOME` as well as a fresh `CODEX_HOME`, and the isolation check fails
  if any user skill appears.
- **eqty-instrument** — fewer false isolation failures under Codex. The
  `config.toml` Codex writes to trust its own working directory is allowed, and
  anything else in it still fails the run (as does any `config.toml` on Python
  below 3.11, which can't read it). A glob such as `**/x.py` is no longer read
  as an absolute path, and `./x` given as an argument (`sed -n '1,9p' ./x`) no
  longer counts as running code; run as a command, it still does.

## 0.2.5 — 2026-10-06

- **eqty-manifest** — the HTML report takes three more inputs written by the
  agent, beside the narrative: `--title` (the run's name, from the manifest's
  metadata), `--session` (one or two sentences on what the session did, starting
  "The session" or "This session"; the script refuses anything else) and
  `--step-notes` (a JSON object of one plain line per compute step). Like the
  narrative, they are scratch, consumed into the HTML. The report gains a stat
  strip, a timeline coloured by each step's verification state, a card per
  compute step with what it consumed and produced, signing identities grouped by
  how they are rooted, and a glossary of only the terms the page uses.
  `SKILL.md` documents the layout and how to write each input.

## 0.2.4 — 2026-10-02

- **eqty-instrument** — the Mode 2 CFG agents are told what their diagram is
  for: answering, for any output the program produces, "where did this come
  from?", meaning which files were loaded, which inputs and settings shaped it,
  and which steps transformed it. The paragraph names neither the project nor
  the tool, and follows the fixed prompt at both levels. Independent agents now
  draw diagrams that agree more: over 8 runs each on llama, L1 Jaccard 0.92
  against 0.81 without it, and L2 0.87 against 0.82, with the same coverage.

## 0.2.3 — 2026-09-30

- **eqty-manifest** — an expired credential now reads *not checked* with its
  expiry date, not "unsupported proof type". The SDK checks a credential's
  `validFrom` / `validUntil` before its signature and stops there, so the
  signature of an expired credential is never checked; the summary says so
  instead of guessing at the proof type. A short-lived OpenShell sandbox
  attestation (`DataIntegrityProof`, valid for ten minutes) was the case that
  showed it. Whether an expired credential was valid when issued still can't be
  told: that needs the SDK to verify at a given time.
- **eqty-manifest** — TPM quotes signed with ECDSA (TPM scheme `0x18`) are now
  checked, alongside RSASSA and RSA-PSS. On the OpenShell manifest the quote's
  signature, PCR claim and key binding now verify. The attestation key is still
  unauthenticated without a pinned TPM root or a verified hardware report that
  vouches for it, and the summary says so.
- **README** — how to update the plugin in Claude Code and Codex.

## 0.2.2 — 2026-09-29

- **eqty-instrument** — the patched program chooses its signer when it starts: the
  VComp notary when `EQTY_NOTARY_URL` is set, a local key otherwise. Whether a
  notary is available depends on where the program is deployed, which reading the
  code can't tell, so the same patch now works on a laptop and inside a VComp
  environment. When the variable is set and the notary can't be reached, the
  program fails rather than signing with a local key, which would emit a manifest
  with no hardware evidence. With the notary, the operator is the notary's DID and
  every export carries its credentials. The rules are in
  `references/eqtysdk.md` §2, and `prediction.md` says which signer the run
  will use.

## 0.2.1 — 2026-09-29

- **eqty-instrument** — Mode 2 now says how to record a call to a hosted model.
  The new `model-call` recipe (`references/eqtysdk.md` §6.11) hashes the HTTP
  request and response bodies as they crossed the wire, never a body rebuilt from
  `messages` or the parsed reply. Those are the bytes vNIM hashes for its
  `Request Body` and `Response Body`, so when the model is served through vNIM the
  two manifests share those nodes; eqty-lineage's handlers follow the same
  convention. With the OpenAI SDK the bytes come from `with_raw_response`. A
  streamed response needs a tee on the HTTP transport, or its edge is reported as
  a gap.
- `static_flow.py` names the recipe for an `openai.ChatCompletion` hand-off. A
  function that returns a value the pass can't type on its own now takes pyright's
  type for it, as its callers already did.

## 0.2.0 — 2026-09-29

- **eqty-instrument never runs your code.** Not the program, its tests, its
  examples or its imports, and it no longer asks you to run the patched program
  or waits for a manifest: running it often needs a cloud deployment that isn't
  there while you instrument. It hands over the patch and a `prediction.md`: the
  command to run, the graph the manifest should show, the assumptions behind it,
  and the checks to run once you have one. This is why the version is 0.2.0.
- **Mode 2 reads the data flow from the source.** After the control-flow graph,
  `static_flow.py` finds what each function hands to which, including through
  files, typed by pyright (the skill asks to install it, and falls back to a
  standard-library pass if you decline). `merge_flow.py` joins that with the CFG:
  an annotated diagram, cross-checks (functions the path reaches with no box,
  hand-offs it couldn't type) and a predicted manifest for every box. On a LoRA
  training script, the static pass agreed with a runtime trace on 57 of 58 facts.
- **Values `@compute` can't hash** (Hugging Face datasets, PEFT models,
  tokenizers, sets, NumPy arrays and more) have a recipe each in
  `references/eqtysdk.md` §6.11, and every hand-built node now records its
  function's source as a `Code` input, as `@compute` does.
- **Auto or HITL is asked only when someone can answer:** not when you already
  said, and not in a non-interactive run.
- The CFG agents are told not to run anything, and `isolated_cfg.py` flags a
  command that would. The path through the program is now given with `--path`
  (was `--run`), and the CFG's first line reads `Path:`.
- **Examples:** a new `examples/mode2/lora_banking77/`, and pygit rebuilt in the
  new flow, auto and HITL. The llama example is retired; it and the earlier
  examples, with their manifests, are in the repository's history.

## 0.1.11 — 2026-09-28

- **eqty-manifest** — when a hardware report verifies, the summary block's
  *Execution environment* lines end with a note: "Verified hardware evidence
  means genuine hardware holding the signing key." Agents quote it instead of
  paraphrasing what a verified report means. Manifests with no verified report
  are unchanged.

## 0.1.10 — 2026-09-28

- **Installs carry only what the agent uses.** The plugin now lives in
  `plugins/eqty-skills/`, and both marketplaces point there, so an install copies
  the two skills, the plugin manifests, `LICENSE` and `NOTICE`: about 0.6 MB, down
  from 9.4 MB. Before, the plugin was the repository root and every install
  copied all of it.
- **Examples moved to the repository root**, in `examples/`, linked from the
  README. No skill step or script used them; they are for people. The
  eqty-instrument overview moved from the skill folder to
  `docs/eqty-instrument.md`, and eqty-manifest's five-line README went.
- Manual installs copy the skills from `plugins/eqty-skills/`; see the README.
  Plugin installs update as usual.

## 0.1.9 — 2026-09-28

- **eqty-manifest** — a request for "a summary" of a manifest now shows the
  verification summary: the agent runs `summary.py`, pastes its block unchanged,
  then says what the run did. Before, "show a summary" could get a prose account
  with no checks run, and a trust answer could retell the block instead of
  pasting it. The paste rule now holds even when the agent's harness already
  shows command output or prefers short answers, and a narrative may call
  something verified only on the block's word. Codex 0.158 and Claude Sonnet: 12
  of 12 summary and check answers pasted the block exactly, up from 0 of 2
  summaries on Codex.
- This release also carries 0.1.8's eqty-instrument fix, which was not published
  on its own.

## 0.1.8 — 2026-09-27

- **eqty-instrument** — the L1 and L2 CFG agents now write every Mermaid node and
  edge label in double quotes, with no backticks, so the diagrams render. The
  label example in the prompt was itself a quote followed by a backtick
  (`"`_cast()` — …"`), which Mermaid reads as an unclosed markdown string; it no
  longer has backticks. On llama, with the purpose-paragraph L1 message, 4/8
  diagrams rendered before and 8/8 after (Mermaid 11.4.1), with boxes, coverage
  and run-to-run agreement unchanged. L2 was not re-tested.

## 0.1.7 — 2026-09-26

- **eqty-manifest** — key binding is now checked on Intel TDX and NVIDIA reports
  too, not only through TPM quotes. When a credential declares `userData: {type:
  "key"}`, the DID's public key must sit in a field the hardware signs: TDX
  `REPORTDATA[32:64]`, the NVIDIA SPDM request nonce. It counts only when the
  report itself verified; a mismatch fails. Evidence without a key claim (older
  `EqtyVComp…V0` reports, Azure runtime-data evidence with no TPM quote) stays
  *not checked*.

## 0.1.6 — 2026-09-25

- **eqty-manifest** — loads more reliably: the description now leads with what
  people ask ("check this manifest", "was it tampered with", "does it verify"),
  says to load the skill as soon as a JSON file turns out to be a manifest, and
  forbids judging tampering from the raw JSON. On Haiku 4.5, "check the manifest
  file … for any tampering" went from reading the raw JSON first (2/2) to loading
  the skill first (4/4).
- **eqty-manifest** — the explanation must quote the summary block through its
  last line, never treat statement order or timestamps as evidence of tampering,
  never swap "missing" and "orphaned", and never attribute intent.
- **eqty-manifest** — statements that all name the same missing system as
  `executedOn` fold into one line (`--full` lists them); absent hardware evidence
  reads *nothing to check* in the problem list too.

## 0.1.5 — 2026-09-25

- **eqty-manifest** — when a hardware attestation's evidence blob is absent,
  unreadable or of an unsupported type, its line now reads *nothing to check —
  evidence blob not in the manifest (urn:cid:…)* instead of *report signature not
  checked · vendor chain not checked*, so it cannot be mistaken for evidence that
  is present but uncheckable. Same wording in the HTML report.

## 0.1.4 — 2026-09-25

- **eqty-manifest** — blobs referenced from an IdentityAttestation's `identity`
  (a confidential VM's runtime data, cloud-init user data, kernel command line,
  container configs, init data) are no longer reported as orphaned; when absent,
  they now count as missing pre-images, which they are.

## 0.1.3 — 2026-09-25

- **eqty-manifest** — key binding is now checked through TPM quotes. When a TPM
  credential declares `userData: {type: "key"}`, the quote's signed extraData must
  be the DID's public key (its P-256 X coordinate). It reads *verified* only when
  the quote verified and is bound to a verified AMD SEV-SNP or Intel TDX report,
  and that report then reads bound to the DID through the quote; a mismatch
  fails. Bare TDX, SEV-SNP and NVIDIA reports stay *not checked*.

## 0.1.2 — 2026-09-25

- **eqty-manifest** — clearer in a sandbox such as Codex: point `UV_CACHE_DIR` at
  a writable temp directory when `~/.cache/uv` is not writable; ask network
  approval for the first verifying run only; never fall back to `--no-verify`
  unless asked; write the report narrative after the verified run, about what the
  run did, never whether it verified.

## 0.1.1 — 2026-09-25

- **eqty-instrument, Mode 2** — step 1 runs under Codex too: `isolated_cfg.py
  --agent codex` starts the control-flow-graph agents as isolated `codex exec`
  processes, audited like the Claude ones. Claude stays the default when both
  are installed.

## 0.1.0 — 2026-09-25

First release of the two EQTY skills, as a Claude Code and Codex plugin.

- **eqty-manifest** — reads an EQTY lineage manifest: parses it, verifies its
  signatures, content addresses, statement integrity and hardware attestation
  evidence, and writes an HTML report. `summary.py` prints every check as one
  block.
- **eqty-instrument** — makes a repo emit a manifest. Mode 1 for LangChain,
  LangGraph and DeepAgents repos (a fixed edit, with `detect.py` to plan it);
  Mode 2 for arbitrary Python (a control-flow-graph-first procedure, auto or
  human-in-the-loop node selection, with `check_graph.py` for the result).
  Ships real before/after runs in `examples/`.
