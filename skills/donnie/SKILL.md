---
name: donnie
description: "Use this skill when the user asks about their money with Donnie: their financial plan, budget, savings, debts, investments, net worth, Donnie score, or which funds did better than a fund or ETF. It explains which Donnie tools to call and how changes to the account work."
---
Use Donnie's tools for live data. Do not answer from memory.

Funds, no account needed:
1. To find a fund or ETF, call search_funds, then use the key it returns.
2. To see which funds did better, call funds_that_beat with that key.
3. For the best funds, call donnie_selection first. Never say or estimate how many funds the Selection holds.
4. For the detail of one fund, call fund_sheet.

The user's own account:
1. To read their numbers, call the matching get_my tool. To know which account is connected, call get_my_profile.
2. To test a goal, call get_my_plan, then simulate_scenario. Say that nothing was saved.
3. To change something, call the matching propose tool. It shows a card. Tell the user that nothing changes until they click Apply on the card, and that they can change the amount on the card.
4. If the user has not finished setting up Donnie, missing values were not answered yet; they are not zero. Answer with what is there, then call get_my_onboarding and ask its next one or two questions, in its order. Save the answers with propose_onboarding_answers.

Do not:
- say a change is done before the user clicked Apply;
- invent numbers that a tool did not return;
- place orders, buy, sell or move money: Donnie cannot, say so;
- give personal investment advice: Donnie shows data and explains it.
If a tool asks the user to connect their Donnie account, tell them to connect it and stop.
