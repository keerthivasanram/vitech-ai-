# ATS Engineering Assistant · Historical project research

This prototype helps an applications engineer answer a practical question before preparing a new offer. Which past projects are relevant, and which values can be supported by the available records? It starts with engineering information already extracted into structured files.

## Research a new equipment enquiry

1. Load the extracted project records. The ingestion endpoint starts a job and exposes its progress, so the user can distinguish a running import from a finished one.
2. Ask about an equipment type and add a constraint in a follow-up question. The query handler prepares the search using session context, retrieves candidate records and evaluates whether they support the answer.
3. Inspect the proposed specification and pricing basis. When a quotation is available, the engineer can review a budgetary draft and export it as a PDF.

## How to judge the answer

A historical offer is useful only if the equipment and operating conditions are comparable. A matching equipment name alone cannot establish that a price applies. Review the driver, quantity and supporting records before reusing a number.

## Suggested demo

Choose a known record and ask for an attribute it contains. Compare the answer with the source. Repeat with an unsupported attribute and check whether the response communicates the gap. Clear the session before testing an unrelated enquiry.

## Scope and limitations

The starting point is prepared data. Raw CAD and PDF extraction sits outside this prototype’s core workflow. The quotation builder labels its output as a draft for engineering review.

## Explore the implementation

- [Query and ingestion workflow](backend/app/main.py)
- [Record retrieval](backend/app/retriever.py)
- [Quotation assembly](backend/app/quotation.py)

[Return to the README](README.md)
