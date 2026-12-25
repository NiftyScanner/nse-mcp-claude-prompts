# How to write a clear question

Put three things in it: **what** you want, **whose** it is, and **which date**. ([Video, 3:48](https://youtu.be/b_X4Lb9lLmo?t=228))

| Part | Example |
|---|---|
| What | closing value |
| Whose | NIFTY 50 |
| Which date | 20 November 2026 |

## A weak question

```text
How is the market?
```

Which market? Which day? Claude has to guess, and the guess may not be what you meant.

## A clear question

```text
Using NSE History, what was the NIFTY 50 close on 20 November 2026?
```

The answer in our test was 25,800.60. Close means the official closing number from NSE. It can be a little different from the last trade of the day.

## Small things that help

- Say "NSE History" in the question, so Claude knows which link to use.
- For a chart, say which kind (line or bar) and what to mark.
- For a long period, add "check for a bonus or a split".
- Ask for the source of each number.
- Choose a day the market was open. "Last trading session" works better than "yesterday".

[Back to the five questions](../README.md#the-five-questions)
