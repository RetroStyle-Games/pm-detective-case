# Етап 4. Калькулятор ресурсів

Естимація є, тепер треба обрати команду, щоб маржа була вигідною.

У тебе є (усе в цій папці, `calculator/data/`):
- `roster.csv` — склад команди (що означає кожна колонка — у [data/README.md](data/README.md));
- `08-rate-card.md` — ставки й правила;
- твоя оцінка із зупинки 03.

## Зроби
- Інструмент — таблицю, скрипт, вебсторінку, будь-що, що допоможе порахувати маржинальність (виручку й собівартість) на команді з ростера. Усе, що захочеш додати до функціоналу, — плюс.
- Порахуй планову маржинальність Christmas Reskin.

## Здати
- інструмент — сюди, у `calculator/`, з короткою інструкцією, як запустити (у цьому README або окремим файлом);
- планову маржинальність — файлом у застосунку.

Де що здаєш — у [README репозиторію](../README.md#де-що-здаєш).

Інструмент: https://stefanitytarchuk.github.io/pm-detective-stefaniia-tytarchuk/
Інструкція:
How to use the Team Profitability Calculator
1. What it does

The page calculates revenue, cost, profit and margin for a team picked from the roster. It starts with the Christmas Edition setup (9 artists, 35 days, $300/day client rate).

2. Quick start
Open the page. The Christmas team is already selected.
Change anything you want: team members, days, rates or scenario parameters.
Read the result in the cards at the top. They update instantly.
3. Result cards (top of the page)
Revenue: billable days × client rate.
Cost: the sum of the selected artists' costs, plus any reserve or rework cost.
Profit: revenue minus cost.
Margin: profit ÷ revenue. The colour shows where you stand:
green means at or above the target margin;
yellow means between the critical and target margins;
red means below the critical margin.
Actual days: all effort, including reserve and rework.
Billable days: the days you can invoice, capped by the upper limit.

The line under the parameters says how many more unpaid artist days fit before the margin drops below target. If you are already over, it shows the overspend in dollars and days.

4. Project parameters
Field	Meaning
Client rate, $/day	What you charge the client per man-day (default 300)
Billable cap, days	Maximum days you can invoice (default 39)
Paid reserve, days	Reserve days the client pays for. They add both revenue and cost.
Unpaid rework, days	Internal rework you absorb. It adds cost only, at $150/day.
Target margin, %	Your goal (default 45)
Critical margin, %	The escalation threshold (default 30)
5. Roster table
✓ checkbox: include or exclude the artist. Unselected rows are dimmed and not counted.
Days: standard effort planned for this artist.
Speed: speed factor (1.0 is standard, 0.9 is faster, 1.1 is slower).
$/day: the artist's daily cost rate. You can edit it.
Available (W1–W4): the artist's total available days over the four weeks.
Adjusted days = days × speed. If this is higher than availability, it turns red: the artist is overbooked.
Cost = adjusted days × rate.
Revenue* = adjusted days × client rate. This is an illustrative split, because the real invoice is based on billable days.
Profit = revenue − cost for that artist.
6. Buttons
Christmas team (9): resets everything to the baseline team.
Select all: selects all 15 artists. Artists with 0 days get 5 days by default.
Clear selection: unselects everyone.
Export CSV: copies the selected team as semicolon-separated text to the clipboard. Paste it into Excel or Google Sheets.
7. Costs by role

The bar chart at the bottom shows cost per role. An orange bar appears if you added reserve or rework days.

8. Calculation logic
Adjusted days = Days × Speed
Cost          = Adjusted days × Rate (+ reserve and rework × $150)
Billable days = MIN(total adjusted days + paid reserve, cap)
Revenue       = Billable days × Client rate
Margin        = (Revenue − Cost) ÷ Revenue
