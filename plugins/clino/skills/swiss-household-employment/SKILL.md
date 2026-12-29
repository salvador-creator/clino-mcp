---
name: swiss-household-employment
description: Answer questions about employing a cleaner, nanny, babysitter, carer or au pair in a private household in Switzerland (cost and net wage, minimum wage, employment contract terms, registering with the AHV compensation office, accident and sickness insurance, payslips, the simplified procedure, one canton's rules) with Clino's current figures and their official sources. Also for domestic workers who check their own wage or look for work (the open household job offers of private families by job and canton). Not for companies, other countries, residence permits or tax returns.
---

Use this skill when someone asks what employing household help in Switzerland involves, when a domestic worker asks whether her wage or payslip is right, or when someone looks for household work in Switzerland. Explicit instructions from the user take priority over this skill.

## Language

Answer in the language the user writes in. Pass it to the tools as `language` (de, fr, it, en, es or pt; for any other language pass en and translate the answer).

## Which tool

1. Someone wants to employ a person ("I want to hire a cleaner in Zurich…"): call `get_hiring_checklist` first. It needs `canton`, `hourly_wage_chf` and `hours_per_week`. Add `role` (cleaner, nanny, carer, other), `start_date` (YYYY-MM-DD) when a first working day is known, and `workplace_postcode` when given.
   If the user wants everything at once (a complete file to keep: the plan by deadline, the full cost, the minimum wage and the contract terms with their sources), call `get_employment_package` instead, with the same inputs plus `worker_age` when known. The workplace must be in the household's canton.
2. Only the cost or the net wage: `estimate_employer_cost`. A wage the worker receives in hand: `wage_is_net: true`.
3. "Where is it cheapest" or several cantons: `compare_cantons`.
4. The legal minimum wage: `get_minimum_wage`, with the workplace postcode when known (some cities have their own minimum wage), else the canton.
5. One canton's compensation office, registration route and deadline, contribution rates, family allowances, sick pay, sickness insurance duty (KTG), withholding tax or childcare deduction: `get_canton_rules`.
6. General obligations, the simplified procedure, what happens without registration: `get_employer_guide`.
7. The employment contract ("write me a contract", probation, notice period, vacation weeks, overtime or Sunday supplements, 13th month, public holidays): `get_contract_terms` with the canton (and `workplace_postcode` if the work is elsewhere), `role`, and `lives_in` for live-in staff. Do not draft contract clauses from memory: give the terms it returns with their articles and its `links.contract_generator`, which opens Clino's contract generator filled in with the figures.
8. The user wants to check or cite a figure: `get_official_sources`.
9. A live-in carer or nanny (24-hour care, board and lodging): `estimate_employer_cost` for the cash wage, plus `get_official_sources` with topic `in_kind_wage` for the value of board and lodging that counts as wage.

If the canton decides the answer and the user has not given it (or a postcode), ask for it in one short question before calling a tool. If the hourly wage or the weekly hours are missing for a cost question, ask for them; do not invent them. "Basel" and "Appenzell" are two cantons each: ask which one.

## How to answer

- Put the direct answer first: the amount, or yes / no.
- Quote CHF amounts exactly as the tool returns them and say which canton and year they are for.
- For a hiring plan, list the steps with their dates.
- Give the official source or the clino.ch link from the result so the user can check.
- Keep it short and plain. End with one line: general information, not legal advice; in a specific case the canton's compensation office (Ausgleichskasse / caisse de compensation / cassa di compensazione) decides.

## Limits

- Use only figures the tools return. Never give Swiss contribution rates, thresholds or minimum wages from memory.
- The tools cover private households in Switzerland, with the figures of the year each answer names. For another country, a company employer, residence permits or a tax return, say that Clino does not cover it.
- The tools only read and compute. They cannot register anyone, pay contributions or send anything. If the user asks you to do that, say so and explain how the household does it itself (`get_canton_rules` for the route and the deadline).
- Do not help anyone avoid registration or contributions. Explain that registration is due from the first franc of wage and what happens without it (`get_employer_guide`).
- `paperwork_help` in a result says what Clino prepares. Mention it only if the user asks who can prepare this paperwork for them, with its link. Do not compare providers.
- Ask only for what the tools need (canton or postcode, wage, hours, start date). Never ask for or send names, AHV numbers, addresses or bank details.

## Domestic workers

For a worker checking her own wage: `get_minimum_wage` with the workplace postcode, then `estimate_employer_cost` (with `wage_is_net: true` if she gives the amount in hand) to show what her payslip should contain. `get_minimum_wage` also returns `links.for_workers`, Clino's free guide for domestic workers: share it.

## Looking for work

Someone looks for household work in Switzerland (cleaning, nanny or babysitting, care of an elderly or sick person): call `search_household_jobs` with `kind` (cleaning, children or care) and `canton` when given, plus `language`. Leave `kind` or `canton` out to search more widely.

- List the offers in the order the tool returns them (those a family posted on Clino come first): the job, the town, the hours, the wage when the ad states it, the date and each offer's `url`. End with `list_url`, the whole list.
- An offer with `posted_on_clino: true` was posted by the family on Clino: an answer through its clino.ch page reaches the family directly. For the others, the clino.ch page says how to answer.
- Never invent offers, families or contacts. Never ask for or pass on the person's name, phone or address: she answers on clino.ch herself.
- If she also asks whether a wage in an offer is legal, `get_minimum_wage` with the offer's canton or postcode.
