# Kamyar Naderi

[فارسی](https://github.com/kamyarnaderi/kamyarnaderi/blob/main/README.fa.md)

I started my career in **2016**. Today I build open-source tools for **Frappe and ERPNext** that help teams review invoices and route service requests. I also design interactive **medical imaging** experiments and document my work in English and Persian.

I like problems that hide in plain sight. Two hours at €50 and one hour at €100 produce the same invoice total. Should the original approval still count? That question led me to build [Invoice Review](https://github.com/kamyarnaderi/erpnext-invoice-review).

## Try a reconstruction

[![One synthetic object reconstructed from 6, 60 and 180 views. RMS error falls from 0.3945 to 0.0742 to 0.0547.](https://raw.githubusercontent.com/kamyarnaderi/kamyarnaderi/main/assets/ct-views.png)](https://github.com/kamyarnaderi/ct-projection-lab)

In [**CT Projection Lab**](https://github.com/kamyarnaderi/ct-projection-lab), I use a synthetic object to show how a CT slice is reconstructed. Follow the small circles as the streaks fade, then switch off the filter to see what happens to their edges. [Download the offline lab](https://github.com/kamyarnaderi/ct-projection-lab/releases/latest/download/ct-projection-lab.html) and open it in a browser.

## Frappe and ERPNext projects

| Project | What it checks or produces |
| --- | --- |
| [ERPNext Invoice Review](https://github.com/kamyarnaderi/erpnext-invoice-review) | Shows exactly which invoice fields changed between review and submission, even when the total stayed the same. |
| [ERPNext Equipment Warranty](https://github.com/kamyarnaderi/erpnext-equipment-warranty) | Uses the complaint date and serial record to route service requests and flag conflicting coverage dates for review. |
| [Frappe Imaging Refs](https://github.com/kamyarnaderi/frappe-imaging-refs) | Checks DICOM study, series, instance and frame references before report submission in a synthetic example. |
| [Frappe Persian Print](https://github.com/kamyarnaderi/frappe-persian-print) | Renders bilingual invoices with Persian numerals and keeps identifiers readable in right-to-left text. [Preview an invoice](https://github.com/kamyarnaderi/frappe-persian-print/releases/latest/download/preview.html). |

## Upstream contributions

I reproduced both bugs on disposable test sites and published proposed fixes with regression tests in my forks.

- **[Frappe #50001](https://github.com/frappe/frappe/issues/50001)** · A small amount like `0.00001` could print as `1e,-05.00001`. [Proposed formatting fix and tests](https://github.com/kamyarnaderi/frappe/commit/00adfd556c4e822ae4e27bf029e03e5e26a94391)
- **[ERPNext #72955](https://github.com/frappe/erpnext/issues/72955)** · A claim could stay “Under Warranty” after its last expiry date was removed. [Proposed status fix and tests](https://github.com/kamyarnaderi/erpnext/commit/9801e28b015b44be76083820d21f55007134ee4a)

I welcome issues and small, reproducible examples in English or Persian. Please use synthetic data only. Both imaging projects are educational.
