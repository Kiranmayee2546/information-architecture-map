# Information Architecture Notes

This project builds on **Project 1: User Persona Development** (SpendWise personas Rohan and Ananya, survey of 11 college students).

## Inputs from the survey
- 10 of 11 students (90.9%) do not track their spending.
- Most wanted: monthly budget alerts (81.8%), quick expense adding (63.6%), savings goals (54.5%).
- Splitting money with friends: only 1 student (9.1%).
- Students complained that existing apps lack expense control, savings features and alerts.

## Structure decisions
| Decision | Reason |
|---|---|
| Four bottom tabs: Home, Add, Charts, Goals | These are the features students asked for most |
| Add Expense is one tap from Home | Rohan wants to add an expense in 2 taps |
| Monthly summary and alert on Home | 81.8% want budget alerts; Ananya wants to stick to a limit |
| Goals has its own tab | Ananya wants to save for a laptop |
| Settings hidden behind the profile icon | Rarely used |
| No bill-splitting section | Only 9.1% wanted it; kept out of version 1 |

## Labelling rules
- Use plain words students already know (Home, Add, Charts, Goals).
- One or two words per label.
- Same word for the same thing everywhere.

## Screen count
6 sections and 22 screens (full list in `datasets/screen-inventory.csv`).
