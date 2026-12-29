# NDIS-Skills
An A.I Skill for reporting and invoicing (Folder structure)

The intention of this repo is to allow NDIS support workers to automate their admin tasks using their own local A.I agents.
Privacy is important, especially the information of others that we're entrusted with

___

Support workers often finish a shift and then face more work: writing up notes, invoicing, monthly reporting and keeping tax records. This project aims to let them write their daily notes once and reuse them for the rest.

Many cloud AI tools send what you type to someone else's servers. NDIS shift notes can include sensitive health and disability details, so this tool is designed to use a local AI model.

### Planned features
- [/] Invoices: turn daily shift notes into invoices
- [/] Monthly reporting: add each shift to a monthly report file
- [ ] Travel log: record work travel in a tax spreadsheet
- [ ] Receipts: add receipt details to the same spreadsheet

### How it will work
After a shift, the support worker writes their daily notes (**/NDIS-Skills/Human/Shift-Note.md).
Hit "Save As" and put it into **/NDIS-Skills/Human/Inbox
The local AI model pulls out the details, such as date, hours, supports provided and travel.
The worker checks and corrects those details.
The tool creates the invoice and updates the monthly report and tax spreadsheet.

Anything missing from the notes should be flagged for the worker, not guessed.

### Privacy
Notes are to be processed by a local model, with no cloud AI service.
Files stay on the user's device unless the user shares or syncs them. Cloud-synced folders and email will send data off the device.
Use made-up data for development, testing and bug reports.
Running AI locally does not by itself meet privacy obligations. Users still need to handle consent, device security, backups and record retention.
Check before you rely on it
Invoices: confirm support item codes, rates, hours and travel charges against the current NDIS Pricing Arrangements and Price Limits.
Reports: read each entry against your original notes.
Tax: check the spreadsheet against your receipts and ATO record-keeping rules. This tool does not give tax advice.
Getting started

### Instructions
Download and extract this repo.
start filling out shift notes **/NDIS-Skills/Human/Shift-Note.md (good idea to keep reporting as you usually do until this system is full-proof_
point your local A.I agent at **/NDIS-Skills/
Your A.I agent should do the rest and save everything into */NDIS-Skills/Human/Outbox/

More setup instructions will be added once there is a working version.

Operating system: Windows / macOS / Linux
Tested Models:
- Qwen4 35B-A3B-Uncensored 4bit
- 
Minimum hardware: Depends on the model and Quantization.

Contact

Sam Cameron
offlinesam@proton.me
