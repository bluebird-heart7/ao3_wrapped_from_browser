# AO3 Wrapped

See your year on Archive of Our Own as a summary: how much you read, your top fandoms, ships, characters, tags and authors, and a few fun extremes.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bluebird-heart7/ao3_wrapped_from_browser/blob/main/ao3_wrapped.ipynb)

## What you get

- Works opened this year, total words read, and what that equals in novels and hours of reading
- Average, median, longest and shortest work
- How many different fandoms, authors and ships you read
- Your most revisited works
- Works per month, plus your busiest month
- Top fandoms, ships, characters, additional tags and authors
- Breakdowns by rating, category, warnings, complete vs WIP, language and length
- Fun extremes: most popular work, hidden gem with the fewest kudos, and oldest work

## How to use it

It takes two parts: a short script collects your history in your browser, and the notebook turns that file into your Wrapped.

### 1. Collect your history (in your browser)

1. Log in to AO3 and open your History page: `archiveofourown.org/users/YOURNAME/readings`
2. Open the browser console:
   - Mac: `Cmd + Option + C`
   - Windows: `Ctrl + Shift + J`
3. Open the notebook (badge above) and copy the script from **cell 1**. Copy only the code between the `"""` lines, not the quotes themselves.
4. Paste it into the console and press Enter.
   - If the browser won't let you paste, type `allow pasting`, press Enter, then paste again.
5. Leave the tab open. The script loads one history page (20 works) every 5 seconds on purpose, so AO3 doesn't block you. A few hundred works take a couple of minutes.
6. When it's done, your browser downloads `ao3_history_2026.json`.

If it stops partway (closed tab, AO3 errors), paste the script again on the same page and it will pick up where it left off.

### 2. Make your Wrapped (in Colab)

1. Run **cell 2** and upload `ao3_history_2026.json` when asked.
2. Run **cell 3**. That's your Wrapped.

To do a different year, change `const YEAR = 2026;` at the top of the script before you paste it.

## Privacy

- The script only reads your own History pages, using the login already open in your browser. It never sees your password.
- Your data isn't sent anywhere. The script saves the file to your computer, and the notebook runs in your own Colab session without contacting AO3.
- The script saves progress in your browser's local storage while it runs and deletes it after a complete run.
- Read the script before you run it. It's short, and you should never paste code into a console without knowing what it does.

## Good to know

- AO3 only stores the **last** time you opened each work. A work you read in March and reopened in January next year counts for next year.
- "Most revisited" uses AO3's all-time visit count, not just this year's.
- Works you marked for later are counted, even if you haven't read them yet.
- Deleted or hidden works count in the total but are left out of the stats.
- Some recent visits show as "3 days ago" on AO3. The script converts these to approximate dates.

## Troubleshooting

| Message or problem | What to do |
| --- | --- |
| Can't paste into the console | Type `allow pasting`, press Enter, then paste again |
| "Open your History page first" | Go to `archiveofourown.org/users/YOURNAME/readings` and paste again |
| "You're not logged in" | Log in to AO3 in that tab, then paste again |
| "AO3 says slow down" | Nothing. The script waits and continues by itself |
| "No works from 2026 found" | Check that `YEAR` matches, and that History is turned on in your AO3 Preferences |

## How this was made

The browser script and the notebook were written with Claude, Anthropic's AI assistant. I described what I wanted, ran it on my own AO3 history, and had the bugs I found fixed along the way. Read the code before running it, as you would with any script.

## Disclaimer

This is an unofficial fan project, not affiliated with AO3 or the Organization for Transformative Works.