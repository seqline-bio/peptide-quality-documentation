# Trace a delivery from purchase order to reorder

When a packing list and a vial label disagree, preserve both numbers. Give each receipt a stable ID and record each item and lot separately. Keep the original evidence in your private records.

## Follow a fictional delivery

The [example traceability file](../examples/Batch-Traceability.csv) follows order `PO-DEMO-1042` from Example Research Supply. On 12 November 2026, the buyer received two packs of 10 vials of Research peptide A, labeled 5 mg per vial.

| Evidence for receipt GR-DEMO-01 | Lot as printed |
| --- | --- |
| Vial label | DEMO-LOT-07 |
| Manufacturer certificate of analysis (COA) COA-DEMO-07 | DEMO-LOT-07 |
| Packing list PL-DEMO-01, revision 1 | **DEMO-LOT-70** |

The [receiving log](../examples/Goods-Receiving-Log.xlsx) shows a variance of zero vials and a lot mismatch. Receiving held all 20 vials and opened [discrepancy QD-DEMO-01](../examples/Quality-Discrepancy-Report.docx). Purchasing requested written clarification and a corrected packing list. The cause remains open. The [reorder review](../examples/Reorder-Review.xlsx) keeps the next purchase on hold.

## Use the blank files

1. **Before ordering**, agree on the item, amount per vial, checks and acceptance criteria. For an existing lot, review its COA before payment. For made-to-order production including OEM, agree on release criteria and COA timing in writing before payment. Obtain the production lot COA after testing and before dispatch. See [lot documentation and timing](https://seqline.bio/current-batch-coa-before-payment).
2. **On delivery**, enter the purchase order, receipt ID and each printed lot number in the [goods receiving log](../templates/Goods-Receiving-Log.xlsx). The lot check compares the three entries exactly, including letter case. A missing number stays unresolved. Variance equals vials received minus vials expected. Leave unknown counts blank. Enter zero only for a confirmed count of zero.
3. **Check the evidence** in the [sample checklist](../templates/Sample-Acceptance-Checklist.xlsx). Use one copy per item and lot. Record a source for each checked item and a reason for each N/A. Mark any discrepancy and assign a reviewer. If there is a delivery issue, retain the shipment evidence and use the [shipping claim form](../templates/Shipping-Claim-Template.docx) under the applicable [shipping terms](https://seqline.bio/shipping).
4. **Preserve revisions** in the [document register](../templates/Document-Register.xlsx). Log one row per document version and receipt. Keep manufacturer COAs separate from independent laboratory reports. Copy expiry and retest dates into their respective columns only if stated. If a correction arrives, record its new revision and review date. Retain the earlier version and link both in the [discrepancy report](../templates/Quality-Discrepancy-Report.docx).
5. **Before reordering**, use a fresh [reorder review](../templates/Reorder-Review.xlsx) to check open issues, the proposed shipment lot, its documents and the new commercial terms. Record the reviewer, decision and date. A reviewer makes each acceptance and purchasing decision. No workbook approves a lot automatically.

The workbooks run independently. Use the same IDs to connect them in the [traceability CSV](../templates/Batch-Traceability.csv). Blue text on pale yellow marks editable fields. The logs have 60 prepared rows. Start another copy when full and keep the IDs unique. Use the [buyer acceptance checkpoints](https://seqline.bio/quality#buyer-acceptance) for additional guidance.

## CSV field dictionary

Use one row per receipt, item and labeled lot. For split shipments, retain the purchase order and give each delivery a separate receipt ID. Import the UTF-8 CSV with identifiers set to text so leading zeros survive. Keep a dated copy before updating a decision.

| Field | What to enter |
| --- | --- |
| `record_id` | Unique, stable identifier for this row. |
| `purchase_order` | Buyer’s purchase order number. |
| `receipt_id` | Delivery identifier shared by the receiving log and document register. |
| `received_date` | Local receipt date in YYYY-MM-DD format. |
| `supplier` | Supplier named on the order. |
| `item` | Product name from the order. |
| `specification` | Labeled amount and unit, such as 5 mg/vial. |
| `packs` | Number of packs received for this item and lot. |
| `vials_per_pack` | Stated number of vials in one full pack. |
| `received_vials` | Actual count, including any partial packs. |
| `label_lot` | Lot exactly as printed on the received label. |
| `coa_id` | Manufacturer COA reference from the document register. |
| `coa_lot` | Lot printed on that COA. |
| `packing_list_id` | Packing list reference. |
| `packing_list_revision` | Version of the packing list used for this comparison. |
| `packing_list_lot` | Lot as printed on that version, even if it differs. |
| `independent_report_id` | Separate laboratory report reference, blank if unavailable. |
| `discrepancy_id` | Linked issue reference, blank if no issue was opened. |
| `decision` | Reviewer’s receiving decision of Hold, Accept or Reject. Leave blank until recorded. |
| `follow_up` | Next action or reference to the documented resolution. |

Keep completed records, private file references, shipping details and supporting documents out of public repositories and issue trackers.
