# FatturaPA sample invoices (Italian e-invoice test data)

Free sample of **realistic, schema-valid Italian electronic invoices** (FatturaPA XML, format FPR12, official schema v1.2.3) for testing ERPs, accounting software, SDI integrations, OCR/AI extraction and e-invoice validators.

- **36 valid invoices** covering 9 real Italian tax scenarios
- **13 defective invoices**, each with exactly one documented error
- `manifest.csv`: index of every file (scenario, document type, totals, expected error)

All data is **synthetic**: no real person or company. Every valid invoice passes the official XSD **and** independent content checks (line totals, VAT summaries, withholding tax, stamp duty, dates, tax code / VAT number / IBAN check digits).

> **Need more?** Generate thousands of invoices, choose scenarios and error rates, with a quality report for every batch:
> 👉 **[Italian E-Invoice Test Data Generator on Apify](https://apify.com/fm_datalab/fatture-elettroniche-test-italia)**

Also on [Hugging Face](https://huggingface.co/datasets/fm-datalab/fatturapa-sample-invoices) · Background and edge cases: [article on DEV](https://dev.to/fmdatalab/free-test-data-for-italian-e-invoices-fatturapa-with-13-broken-ones-on-purpose-224f)

## Scenarios
| Scenario | What it covers | |
|---|---|---|
| `ordinary_b2b` | Ordinary B2B, VAT 4/10/22%, discounts, article codes | [example](valid/ITTRNVEA96M50C352V_0026P.xml) |
| `professional_withholding` | Professional with withholding tax RT01 20% + INPS 4% (TC22) | [example](valid/ITPCLMLD81H61C707D_0027Y.xml) |
| `forfettario` | Flat-rate regime RF19, Natura N2.2, virtual stamp duty | [example](valid/ITSCRRMN02S61I462P_002CM.xml) |
| `deferred_ddt` | Deferred invoice TD24 with delivery notes (DDT) | [example](valid/IT18603200835_002B1.xml) |
| `reverse_charge_construction` | Construction reverse charge, Natura N6.3 | [example](valid/IT26524910267_002C0.xml) |
| `credit_note` | Credit note TD04 linked to the original invoice | [example](valid/ITPCLMLD81H61C707D_0026C.xml) |
| `b2c_private` | Private customer (tax code only, recipient 0000000) | [example](valid/ITPCLMLD81H61C707D_0028I.xml) |
| `eu_services` | Services to EU customer, Natura N2.1, recipient XXXXXXX | [example](valid/ITPCLMLD81H61C707D_0027H.xml) |
| `split_payment` | Split payment (VAT due "S") | [example](valid/ITTRNVEA96M50C352V_002LM.xml) |

## Defective invoices
Each file in `defective/` is a valid invoice with **one** deliberate error. Use them to check that your software rejects what it should.

| Defect | Expected error code | Description | File |
|---|---|---|---|
| `missing_natura` | `MISSING_NATURA` | Line with 0% VAT rate and no Natura code | [view](defective/ERR_missing_natura_ITDSERTR01M06L057V_002N1.xml) |
| `wrong_vat_amount` | `WRONG_VAT_AMOUNT` | VAT summary Imposta does not match taxable amount x rate | [view](defective/ERR_wrong_vat_amount_ITTRNVEA96M50C352V_002D6.xml) |
| `wrong_line_total` | `WRONG_LINE_TOTAL` | PrezzoTotale differs from unit price x quantity | [view](defective/ERR_wrong_line_total_IT72995840641_002E3.xml) |
| `invalid_customer_vat_number` | `INVALID_CUSTOMER_VAT_NUMBER` | Customer VAT number (Partita IVA) with wrong check digit | [view](defective/ERR_invalid_customer_vat_number_ITTRNVEA96M50C352V_0022D.xml) |
| `invalid_tax_code` | `INVALID_CUSTOMER_TAX_CODE` | Codice fiscale with wrong check character | [view](defective/ERR_invalid_tax_code_ITDSERTR01M06L057V_002EH.xml) |
| `missing_withholding` | `MISSING_WITHHOLDING_BLOCK` | Lines subject to withholding tax but no DatiRitenuta block | [view](defective/ERR_missing_withholding_ITBBTDRS75T53F205L_0028F.xml) |
| `wrong_document_total` | `WRONG_DOCUMENT_TOTAL` | ImportoTotaleDocumento differs from the sum of VAT summaries | [view](defective/ERR_wrong_document_total_ITTRNVEA96M50C352V_002BC.xml) |
| `due_date_before_invoice` | `DUE_DATE_BEFORE_INVOICE` | Payment due date before the invoice date | [view](defective/ERR_due_date_before_invoice_IT21824880500_00243.xml) |
| `invalid_iban` | `INVALID_IBAN` | IBAN with two swapped digits | [view](defective/ERR_invalid_iban_IT87168970512_002GW.xml) |
| `missing_vat_summary` | `MISSING_VAT_SUMMARY` | Missing VAT summary for one of the rates used | [view](defective/ERR_missing_vat_summary_ITPCLMLD81H61C707D_00225.xml) |
| `missing_stamp_duty` | `MISSING_STAMP_DUTY` | VAT-exempt amount above €77.47 without stamp duty | [view](defective/ERR_missing_stamp_duty_ITLNRSNT97A56A887T_002HP.xml) |
| `invalid_document_type` | `XSD_INVALID` | TipoDocumento not allowed by the schema | [view](defective/ERR_invalid_document_type_ITLNRSNT97A56A887T_0027B.xml) |
| `natura_with_vat_rate` | `NATURA_WITH_VAT_RATE` | Line with both a 22% VAT rate and a Natura code | [view](defective/ERR_natura_with_vat_rate_ITSFFPFL84P19E131U_002GL.xml) |

## Structure
```
valid/        36 correct invoices
defective/    13 invoices with one documented error
manifest.csv  index of every file
```
File names follow the SDI convention `IT<sender ID>_<progressive>.xml`; defective files are prefixed with `ERR_<defect>_`.

## Disclaimer
Names, tax codes (codice fiscale), VAT numbers (partita IVA), IBANs and amounts are **fictitious**. Codes are formally valid but randomly generated and may coincide by chance with real entities. **For testing only: never submit these files to SDI as real invoices.**

## License
Sample data released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free to use, also commercially, with attribution to FM Data Lab.

---

## 🇮🇹 In breve
Fatture elettroniche XML FatturaPA **sintetiche ma valide** per collaudare gestionali, integrazioni SdI ed estrattori AI: 36 fatture corrette su 9 scenari fiscali (forfettario, ritenuta d'acconto, reverse charge, split payment, TD04, TD24...) e 13 fatture con un errore voluto e documentato. Per generarne migliaia, con scenari e percentuale di errori a scelta: **[Actor su Apify](https://apify.com/fm_datalab/fatture-elettroniche-test-italia)**.
