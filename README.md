![Ilya — Retention and analytics](./header.svg)

I lead a team focused on retention. We decide who to reach, when to send a message and how to tell whether it brought people back. I’m learning to write the queries behind those decisions.

### On my desk

`🟢 SQL` `🟡 ClickHouse` `🔵 Python` `🟣 pandas` `🟠 HTML` `🔷 CSS`

I’m building a small campaign report from scratch. The plan is to calculate click rates in ClickHouse, check the numbers in Python and turn the results into a responsive email.

### A question from the report

**How can a campaign get a 50% click rate when only one in three people clicked?**

Four emails reached three people. One person received two emails and clicked both. The other two didn’t click.

| Metric | Calculation | Result |
| --- | ---: | ---: |
| Emails with a click | 2 / 4 | **50%** |
| People who clicked | 1 / 3 | **33.3%** |

For audience engagement, I’d report **one in three people**. For retention, I’d compare the share of people who came back within seven days against a control group.
