# GenLayer Portal — Builder > Projects: GrantDesk (pipeline minggu ke-3, slot reset Senin 28 Dec 2026 06:59 WIB)

Paket siap salin format Project Explorer terbukti (WarrantyDesk/MilestoneDesk/AppealDesk/PermitDesk). 20-4.000 PTS, poin bukan tunai, penerimaan tidak terjamin. Form TIDAK menyimpan isian bila back ditekan — jangan back di tengah form. Cek My submissions dulu; jangan submit sebelum slot reset.

## LANGKAH PARENT SEBELUM SUBMIT (repo unik — PAT tidak bisa buat repo)
1. Buat repo GitHub BARU via browser: `Pras454/grant-desk` (publik, kosong, tanpa README awal).
2. Jalankan `cd ~/workspace/genlayer/project5 && python3 push-to-github.py` (root repo baru, termasuk index.html + logo.png).
3. Verifikasi https://github.com/Pras454/grant-desk HTTP 200.
JANGAN pakai root Pras454.github.io sebagai Evidence/GitHub (duplikat ditolak); subfolder pras454.github.io/grant-desk/ hanya Website live + hosting evidence JSON.

## Urutan isi dari atas
1. Application Date: biarkan.
2. **01 Identity — Choose logo**: upload `logo.png` paket ini (512x512 PNG, 11239 byte, syarat 128-2048 px maks 2 MB — lolos).
3. **Project Name**: Field 1. **Primary Tag**: Dispute Resolution (terbukti ada di dropdown live). **Tag 1**: Evidence Assessment. **Tag 2**: Oracle Verification (bila opsi persis tidak ada, ambil topik terdekat).
4. **02 One-liner**: Field 2. **03 Description**: Field 3. **04 Demo URL**: KOSONGKAN.
5. **05 How-to**: Step 01 Field 4-5, Add another step, Step 02 Field 6-7, Add another step, Step 03 Field 8-9.
6. **06 Expected verification outcome**: Field 10. **Contract Link 1**: Field 11.
7. **07 Website**: Field 12. **GitHub**: Field 13.
8. **Evidence wajib GitHub Repository**: Add Evidence, tempel Field 14. Hapus kotak evidence kosong tambahan. Bila form menolak: STOP, screenshot pesan persis.
9. Captcha, Submit contribution sekali, screenshot hasil. Jangan submit ulang.

## Field 1 — Project Name (9 karakter)
```
GrantDesk
```

## Field 2 — One-liner (158 karakter)
```
GrantDesk: grant-proposal verdicts judged on-chain — validators fetch public rules and evidence and agree fund_full / fund_partial / revise_resubmit on-chain.
```

## Field 3 — Description (856 karakter)
```
GrantDesk is a web app for grant-proposal verdicts judged on-chain on GenLayer. Rules are published as a public page; a proposal is opened with a label, rules URL and type, an evidence page is attached, and GenLayer validators fetch both pages and judge them with an LLM under consensus, recording fund_full / fund_partial / revise_resubmit / reject_proposal / inconclusive on-chain. The live app shows proposals read directly from Studionet, explains the workflow, and generates an evidence JSON plus create_proposal arguments. New work: GrantReviewJudge contract (Studionet 61999, 0x70eF7eF2214839059F3929426558525f6d2a9554) with a deterministic funding_percent view, and this frontend, distinct from our earlier Desk projects and standalone Intelligent Contracts. Verified live with 6 asserted PASS cases (see repo test output). AI assistance disclosed.
```

## Field 4 — How-to step 1 heading (17 karakter)
```
Open the live app
```

## Field 5 — How-to step 1 instruction (158 karakter)
```
Open https://pras454.github.io/grant-desk/ . Read the workflow and the live proposal list loaded from Studionet. No wallet, key or funds are needed to review.
```

## Field 6 — How-to step 2 heading (18 karakter)
```
Check the contract
```

## Field 7 — How-to step 2 instruction (181 karakter)
```
Open the Contract Link (GenLayer Explorer) for GrantReviewJudge on Studionet 61999 and confirm the contract address and its transactions, including the verified live test proposals.
```

## Field 8 — How-to step 3 heading (29 karakter)
```
Try a new proposal (optional)
```

## Field 9 — How-to step 3 instruction (240 karakter)
```
In the app, fill the generator to get an evidence JSON and exact create_proposal arguments, then submit create_proposal, add_evidence and resolve_proposal in GenLayer Studio (linked from the app) using public https rules and evidence pages.
```

## Field 10 — Expected verification outcome (309 karakter)
```
The steward sees the live GrantDesk app with proposals read from Studionet and their verdicts. The Explorer contract link shows GrantReviewJudge at 0x70eF7eF2214839059F3929426558525f6d2a9554 with matching deploy and resolve transactions, proving the app is backed by a real Intelligent Contract, not a mockup.
```

## Field 11 — Contract Link 1 (87 karakter)
```
https://explorer-studio.genlayer.com/address/0x70eF7eF2214839059F3929426558525f6d2a9554
```

## Field 12 — Website (37 karakter)
```
https://pras454.github.io/grant-desk/
```

## Field 13 — GitHub (repo baru unik) (37 karakter)
```
https://github.com/Pras454/grant-desk
```

## Field 14 — Evidence wajib GitHub Repository (root repo baru unik) (37 karakter)
```
https://github.com/Pras454/grant-desk
```

## Detail pendukung
Contract (Studionet 61999):
0x70eF7eF2214839059F3929426558525f6d2a9554
Deploy tx: 0x947f3ff76aa995780aaecc4a2c80943cee113e0589be8546cbb0aa7862d85161
create_proposal tx: 0x4b613f37adfb9ff0cbc9f61a291b7df0d21f9225a2ad80275110d7c00c59ce04
create_proposal tx: 0x8f01cecdb6f585a3fa1ef5e241a44632c732bb665b3a57a8f884da0cba5db9e7
create_proposal tx: 0x5c66d2b4d0c6e4fda739416e01144e0ff823c1f7f824fbd6fcf00703e23738cd
create_proposal tx: 0x822a1e7b151d0be596c80773a78ea6dcc89926bed94102bfc61d554c92d35843
create_proposal tx: 0x362a7d258a45adb6dfccecd7e20d68a1669d895499ed1ca5fb8817ece0c5288b
create_proposal tx: 0x7da6d7018800417ab3ec1d5903182f3d81df341ecdfa0ee256148946950abf2e
add_evidence tx: 0x32162eeddebab26967d802726da80dcc2d77272439b4e3972ba41e280ead7362
add_evidence tx: 0xb67ddfd8bf51869e2e2710711d14f11197120ce687b60244bff42982f7445bab
add_evidence tx: 0x861c82583736c74202b30750b18ec400d7a0ae78a45a468612f118d523862545
add_evidence tx: 0x7287cf42addc65a60606d61c1472beacfe7dad217d2afddf54eb0ef908d63491
resolve_proposal tx: 0xadf9c526f2bd897bab591b479607d477dfa2ccf3e2cf742e83b4862b61ac466a
resolve_proposal tx: 0x7eb2a1d620087b6edadd23f4adf791bffade4b220c077079143bbf4417062cd4
resolve_proposal tx: 0x45e78e3f22f169283f7eedbeb131416770fdc14772b81a12046299128388a3b4
resolve_proposal tx: 0xb6f0dc4d243ee348fb2da56ad91bb66293b3bfe1aa2dd12fb2918bbf3a43db2e
resolve_proposal tx: 0xfe85f4d7937a9050b9f20bc2e3b3a222e82453e8b1ae9ad8c236e9ec3eb88011
cancel_proposal tx: 0x6f2a1290f8759da36d50fed23da54d92b9fbb53980aceab7fccc2380a47ed461
Agent wallet: 0x7938801e593FFfab846179728591fcaaAE546fc6
Logo: logo.png 512x512, 11239 byte.
Hasil uji: PASS case0 expected fund_full got fund_full; PASS case1 expected fund_partial got fund_partial; PASS case2 expected revise_resubmit got revise_resubmit; PASS case3 expected reject_proposal got reject_proposal; PASS case4 expected inconclusive got inconclusive; PASS case5 expected cancelled got cancelled

Kejujuran karya: produk baru domain grant-proposal verdicts judged on-chain (kontrak GrantReviewJudge + frontend GrantDesk), bukan submit ulang WarrantyDesk/MilestoneDesk/AppealDesk/PermitDesk atau IC standalone. Bukti uji dokumen JSON contoh di repo sendiri, dinyatakan di README. AI assistance disclosed di Description.
