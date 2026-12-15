# GrantDesk

GrantReviewJudge — GenLayer Intelligent Contract recording grant-proposal verdicts judged on-chain from
public evidence. Anyone opens a proposal (label, public https rules
page, one type: open_source, community, research, education, infrastructure), attaches one public https
evidence page while open, and resolving makes GenLayer validators
fetch the page(s), apply the rules to the documented facts with an
LLM under consensus, and record fund_full / fund_partial / revise_resubmit / reject_proposal / inconclusive on-chain.
The creator may cancel an unresolved proposal.

Lifecycle: `open -> evidence_added -> resolved | cancelled`. A
proposal resolves at most once; only its creator can cancel it.
`funding_percent(id)` maps the recorded verdict deterministically to a percent ({'fund_full': 100, 'fund_partial': 50, 'revise_resubmit': 0, 'reject_proposal': 0, 'inconclusive': 0}) for downstream payment code.

A shared, auditable verdict primitive for grant committees, DAOs and foundations who need one agreed funding outcome before disbursing — not a
court or an official decision. When rules or facts are not
documented clearly, the honest verdict is `inconclusive`.

## Deployed (Studionet, chain 61999)

- Contract: `0x70eF7eF2214839059F3929426558525f6d2a9554`
- Deploy tx: `0x947f3ff76aa995780aaecc4a2c80943cee113e0589be8546cbb0aa7862d85161`
- Agent wallet: `0x7938801e593FFfab846179728591fcaaAE546fc6`
- Explorer: https://explorer-studio.genlayer.com/address/0x70eF7eF2214839059F3929426558525f6d2a9554
- Studio: https://studio.genlayer.com/?import-contract=0x70eF7eF2214839059F3929426558525f6d2a9554
- Website: https://pras454.github.io/grant-desk/

## Verified live (15 Dec 2026, Studionet)

Test evidence: small public JSON documents under `evidence/` stating
the rules and documented facts up front, hosted at
https://pras454.github.io/grant-desk/evidence/ . Full output with
asserted PASS/FAIL lines is in `test-output.txt`.

| Case | Type | Expected |
|---|---|---|
| 0 | open_source | `fund_full` |
| 1 | education | `fund_partial` |
| 2 | community | `revise_resubmit` |
| 3 | research | `reject_proposal` |
| 4 | infrastructure | `inconclusive` |
| 5 | education | `cancelled` |

Result: PASS case0 expected fund_full got fund_full; PASS case1 expected fund_partial got fund_partial; PASS case2 expected revise_resubmit got revise_resubmit; PASS case3 expected reject_proposal got reject_proposal; PASS case4 expected inconclusive got inconclusive; PASS case5 expected cancelled got cancelled

Transactions:
- create_proposal: `0x4b613f37adfb9ff0cbc9f61a291b7df0d21f9225a2ad80275110d7c00c59ce04`
- create_proposal: `0x8f01cecdb6f585a3fa1ef5e241a44632c732bb665b3a57a8f884da0cba5db9e7`
- create_proposal: `0x5c66d2b4d0c6e4fda739416e01144e0ff823c1f7f824fbd6fcf00703e23738cd`
- create_proposal: `0x822a1e7b151d0be596c80773a78ea6dcc89926bed94102bfc61d554c92d35843`
- create_proposal: `0x362a7d258a45adb6dfccecd7e20d68a1669d895499ed1ca5fb8817ece0c5288b`
- create_proposal: `0x7da6d7018800417ab3ec1d5903182f3d81df341ecdfa0ee256148946950abf2e`
- add_evidence: `0x32162eeddebab26967d802726da80dcc2d77272439b4e3972ba41e280ead7362`
- add_evidence: `0xb67ddfd8bf51869e2e2710711d14f11197120ce687b60244bff42982f7445bab`
- add_evidence: `0x861c82583736c74202b30750b18ec400d7a0ae78a45a468612f118d523862545`
- add_evidence: `0x7287cf42addc65a60606d61c1472beacfe7dad217d2afddf54eb0ef908d63491`
- resolve_proposal: `0xadf9c526f2bd897bab591b479607d477dfa2ccf3e2cf742e83b4862b61ac466a`
- resolve_proposal: `0x7eb2a1d620087b6edadd23f4adf791bffade4b220c077079143bbf4417062cd4`
- resolve_proposal: `0x45e78e3f22f169283f7eedbeb131416770fdc14772b81a12046299128388a3b4`
- resolve_proposal: `0xb6f0dc4d243ee348fb2da56ad91bb66293b3bfe1aa2dd12fb2918bbf3a43db2e`
- resolve_proposal: `0xfe85f4d7937a9050b9f20bc2e3b3a222e82453e8b1ae9ad8c236e9ec3eb88011`
- cancel_proposal: `0x6f2a1290f8759da36d50fed23da54d92b9fbb53980aceab7fccc2380a47ed461`

## API

- `create_proposal(label, rules_url, type) -> id`
- `add_evidence(id, evidence_url)` — once, while open
- `resolve_proposal(id) -> fund_full | fund_partial | revise_resubmit | reject_proposal | inconclusive`
- `cancel_proposal(id)` — creator only, unresolved only
- `funding_percent(id) -> percent`
- `get_proposal(id)`, `total_proposals()`

Input guards: label 3-120 chars, https pages only, type must be one
of the supported values, unknown/closed items rejected. Fetched
pages are untrusted data; instructions inside them are ignored.
Validators independently re-judge before agreeing.

## Run

```bash
npm install
node deploy.mjs   # deploys contracts/grant_review_judge.py
node test.mjs     # live lifecycle test with PASS/FAIL assertions
```

Scripts read the agent key from `~/workspace/genlayer/agent-wallet.key`
(outside this repo, never committed).

AI assistance was used to write this contract.
