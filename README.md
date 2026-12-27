# DocExtract profiles

Ready-made profiles for [DocExtract](https://mowpdf.com/docextract/), a Windows app that reads the same fields and tables from a stack of PDFs into one Excel file, on your own PC.

A profile tells DocExtract where the values are on one kind of form. It holds the form's printed labels and positions, and never the values from anyone's document.

## India

| Profile | Form | Reads | Good to know |
|---|---|---|---|
| [irctc_ticket](india/irctc_ticket.yaml) | IRCTC e-ticket (Electronic Reservation Slip) | PNR, train, journey dates and times, passengers, fare, GST details | Needs DocExtract 1.2.1. New and tested on one ticket so far, so please check the results |
| [form_26as_traces](india/form_26as_traces.yaml) | Form 26AS (TRACES) | PAN, name, years, TDS by deductor with each transaction, refunds | With several deductors, all totals are read, but only the first one's transactions |
| [itr_acknowledgement](india/itr_acknowledgement.yaml) | ITR acknowledgement, any ITR form | Taxpayer, income, tax, refund or payable, filing date | |
| [itr1_sahaj_filed_return](india/itr1_sahaj_filed_return.yaml) | ITR-1 (SAHAJ), filed return | Salary, other income, deductions, tax computation, taxes paid, bank details | |
| [tis_taxpayer_information_summary](india/tis_taxpayer_information_summary.yaml) | Taxpayer Information Summary (TIS) | Taxpayer details and the summary by category | The source-wise annexure is read for the first category only |
| [sbi_netbanking_statement](india/sbi_netbanking_statement.yaml) | SBI account statement saved from OnlineSBI | Account and branch, every transaction, closing balance | Not for the statement SBI sends by email, which has another layout |
| [nps_tier1_govt_protean](india/nps_tier1_govt_protean.yaml) | NPS statement, Tier I (government) | Subscriber, investment summary, holdings by scheme, contributions | |
| [nps_tier2_pop_protean](india/nps_tier2_pop_protean.yaml) | NPS statement, Tier II | Subscriber, point of presence, investment summary | |

## United States

| Profile | Form | Reads | Good to know |
|---|---|---|---|
| [irs_w2_copy_b](us/irs_w2_copy_b.yaml) | Form W-2, Copy B | Employer, employee, wages and tax boxes | Reads the top copy on each page |
| [irs_1099_nec_copy_b](us/irs_1099_nec_copy_b.yaml) | Form 1099-NEC, Copy B (Rev. 12-2026) | Payer, recipient, compensation, tax withheld | Reads the first state line only |
| [irs_w9_2024](us/irs_w9_2024.yaml) | Form W-9 (March 2024) | Name, business name, address, taxpayer number | The tax-classification ticks are not read |

All of these except the IRCTC ticket are already in the app, under **File > Ready-made templates**.

## How to use one

1. Open the profile here and click **Download raw file**.
2. In DocExtract, choose **File > Open profile** and pick the file.
3. Open one of your PDFs and test it. If the values look right, convert the whole folder.

Layouts change from year to year, so test a profile on one PDF before you rely on it. DocExtract marks the values it isn't sure about.

## Share your profile

Made a profile for a form that others get too? Send it in, and I'll add it here after checking it.

1. **Check it for private details.** Open your `.yaml` file in Notepad and look at `sample_file`, `description` and the `keywords` list near the top. A file name or a page heading can hold someone's name or a company. Change `sample_file` to `sample.pdf` and delete any keyword that isn't printed on every copy of the form.
2. **Send it.** [Open an issue](https://github.com/AdRaw-App-Studio/docextract-profiles/issues/new), name the form and paste the text of the file. If you know GitHub, a pull request is welcome too.
3. **No GitHub account?** Paste it in a post on [r/DocExtractCommunity](https://www.reddit.com/r/DocExtractCommunity/) and I'll add it for you.

Send only the profile, never the PDF. By sending it, you agree that it can be published here for anyone to use.

## Ask for a profile, or report a problem

Post in [r/DocExtractCommunity](https://www.reddit.com/r/DocExtractCommunity/) or open an issue here. Please never upload a real document, and blank out personal details in screenshots.

DocExtract is made by AdRaw App Studio and is not connected with IRCTC, the Income Tax Department, SBI, Protean, the IRS or any other issuer of these forms.
