# NSE MCP questions for Claude

Ready questions in Hinglish and English for beginners: ask NSE's market data in plain words, no coding, with a video that shows every button. This is not a server or a program, so there is nothing to install.

[![Watch the video: how to use NSE MCP with Claude](https://img.youtube.com/vi/b_X4Lb9lLmo/maxresdefault.jpg)](https://youtu.be/b_X4Lb9lLmo)

**[Watch the video](https://youtu.be/b_X4Lb9lLmo)** (12 minutes, in Hinglish)

NSE MCP is a free link from NSE, India's National Stock Exchange. Think of it as a wire: Claude on one side, NSE's data on the other. You ask, it reads the data and answers with numbers or a chart. It only reads. It cannot place an order.

## The two links

Compare them with [NSE's own page](https://www.nseindia.com/nse-mcp) before you add them. If a link does not match, do not press Continue.

| Name | What it has | Link |
|---|---|---|
| NSE History | Days that are over | `https://mcp.nseindia.in/bhavcopy/cm/mcp` |
| NSE Live | The running market, 1 to 3 minutes late | `https://mcp.nseindia.in/cmmkt/mcp` |

On Claude's Free plan you can add one custom link, so start with NSE History. All five questions use it.

## Connect it in 6 steps

1. In the Claude chat box press **+**, then **Plugins**, then **Add or manage plugins**.
2. At the top right press **Add**, then **Add custom connector**.
3. Paste the NSE History link in **Server URL**.
4. A yellow warning comes for every custom link. Check the address against NSE's page, then press **Continue**.
5. Type the name `NSE History`. Leave **No sign-in** as it is and press **Add**. It should say Connected.
6. Go to **+**, **Plugins**, **Connectors** and see that the switch is on. Open a new chat.

Stuck? See [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Try this one first

```text
NSE History se 20 November 2026 tak ke 12 mahine ka NIFTY 50 ka line chart banao.
Sabse upar aur sabse neeche ka din mark karo.
Labels Roman Hinglish mein.
```

In English:

```text
Using NSE History, draw a line chart of NIFTY 50 for the 12 months up to 20 November 2026.
Mark the highest day and the lowest day.
Write the labels in simple English.
```

## The five questions

Each page has the question in both languages, what we got, and what to check.

| Question | What it shows | Video |
|---|---|---|
| [1. Market dashboard for one day](prompts/01-market-dashboard.md) | The whole day on one screen | [0:40](https://youtu.be/b_X4Lb9lLmo?t=40) |
| [2. NIFTY 50 for 12 months](prompts/02-nifty-12-month-chart.md) | One year of the index in one line | [4:22](https://youtu.be/b_X4Lb9lLmo?t=262) |
| [3. One share against NIFTY 50](prompts/03-stock-vs-nifty.md) | Did the share fall, or did the whole market fall? | [5:43](https://youtu.be/b_X4Lb9lLmo?t=343) |
| [4. Read one share in 5 steps](prompts/04-read-one-stock.md) | Average, volume, delivery, 52-week high, dividend or bonus | [5:43](https://youtu.be/b_X4Lb9lLmo?t=343) |
| [5. A bonus, or a real fall?](prompts/05-bonus-or-real-fall.md) | The day a share showed half its price | [9:00](https://youtu.be/b_X4Lb9lLmo?t=540) |

More files:

- [How to write your own question](prompts/how-to-write-a-question.md)
- [all-prompts.txt](all-prompts.txt), everything in one plain file
- [nse-mcp-5-questions.pdf](nse-mcp-5-questions.pdf), one page to print

These are example questions, not advice.

## What this data does not give

- Option prices and future prices
- SENSEX, which belongs to another exchange
- Orders. It cannot buy or sell.
- Old prices adjusted for a bonus or a split. If a price suddenly halves, check for those first.

To practise with options and futures, there is a [free paper trading desk on NiftyScanner](https://niftyscanner.in/paper-trading/?utm_source=github&utm_medium=referral&utm_campaign=nse_mcp). Its prices are simulated and the money is virtual.

## If it does not connect

1. Does the link start with `https` and end with `/mcp`?
2. Is the switch on?
3. Did you open a new chat?

## About

Made by [NiftyScanner on YouTube](https://www.youtube.com/@NiftyScannerIN). We are not connected with NSE or Anthropic. NSE's data has its own [terms on NSE's page](https://www.nseindia.com/nse-mcp).

The questions and guides are free to share and change under [CC BY 4.0](LICENSE). For learning only.
