# The Smoko Brief

A daily two-host podcast made for one listener. Every morning a GitHub Actions job:

1. **Listens.** Reads the last day of NZ news feeds (RNZ Country and Business, Farmers Weekly, Rural News, interest.co.nz, Beehive releases) and, if you add an X key, the top X posts on your topics and watched accounts.
2. **Writes.** Claude picks the stories and writes a two-host conversation, with an acting direction on every line. It may only say what the sources say.
3. **Performs.** ElevenLabs (Eleven v4, Text to Dialogue) voices both hosts, following the directions.
4. **Delivers.** ffmpeg adds a sting and levels it, then the episode goes onto a podcast feed hosted by GitHub Pages. Your podcast app picks it up like any other show.

Everything you would want to change is in `config.toml`: show name, hosts and voices, length, topics, X searches, accounts and feeds.

## Set up (about 15 minutes)

1. **Create a GitHub repo** and put these files in it. On the free plan the repo must be public for GitHub Pages to work.
2. **Add your keys** under Settings → Secrets and variables → Actions → New repository secret:
   - `ANTHROPIC_API_KEY` from the Claude Console (platform.claude.com)
   - `ELEVENLABS_API_KEY` from your ElevenLabs account (an unrestricted key is simplest; a restricted one needs text to speech)
   - `X_BEARER_TOKEN` from console.x.com (optional; leave it out and the show runs on news feeds alone)
3. **Do a free test run.** Actions tab → Daily podcast → Run workflow → mode `dry-run`. This spends nothing. It publishes a short test tone and the log shows how many items each news feed returned.
4. **Turn on Pages.** Settings → Pages → Deploy from a branch → `gh-pages`, folder `/ (root)`.
5. **Follow the feed.** Open `https://<your-username>.github.io/<repo-name>/`, copy the feed address and add it in your podcast app with "Follow a show by URL".
6. **Make a real episode.** Run workflow again with mode `full`. From then on it runs by itself every morning, normally by 6am NZ time. GitHub's timer is best-effort, so the workflow has four time slots between 5:37 and 7:07am (an hour earlier in winter) and the first one to run makes the episode.

`script-only` mode writes and prints the script in the Actions log without using any ElevenLabs characters. Handy while you tune the hosts and topics. `voices` mode lists every voice on your ElevenLabs account with its ID.

To run it on your own machine: `pip install -r requirements.txt`, install ffmpeg, then `python podcast.py --dry-run`.

## What it costs (rough, US dollars)

| Part | Per episode | How to change it |
| --- | --- | --- |
| X posts | up to $0.40 (80 posts at $0.005) | `max_posts` under `[x]`, or leave X off |
| Voices | about 4,800 ElevenLabs characters for 5 minutes, drawn from your plan | `minutes` under `[show]` |
| Script | about $0.10 | `model` under `[claude]` |

So roughly $15 a month in cash with X, about $3 without, as long as the voices fit inside your ElevenLabs plan. A daily 5-minute show uses about 145,000 characters a month. ElevenLabs' API pricing page lists 75,000 included characters on Starter, 275,000 on Creator and 1,238,000 on Pro for Eleven v4 and v3, with a rate of $0.08 per 1,000. On Starter, set `minutes` to about 2.5. GitHub Actions and Pages are free at this size.

## Good to know

- **It is a personal feed.** The feed asks podcast directories and search engines not to list it, but the address works for anyone who has it, and on the free GitHub plan so is the repo. The news feeds are meant for personal use (RNZ's terms say so explicitly), so don't share the feed without checking each source's terms. With GitHub Pro you can make the repo private and set `feed_slug` to a random string so the address can't be guessed.
- **No repeats.** Stories offered to one episode are not offered again the next day. If nothing new turned up overnight, there is no episode.
- **Check its work.** Each episode's show notes link the sources behind every story, and a transcript sits next to the audio (`episodes/<date>.txt`).
- **Voices.** The defaults are two ElevenLabs library voices, Alicia and Baxter. If a run fails on a voice, add it to My Voices in ElevenLabs or swap in the ID of one you already have. ElevenLabs is retiring its old Default voices on 31 December 2026, so don't pick one of those.
- **X is untested against the live API.** X's own documentation disagrees with itself on one parameter name, so the script tries both. The searches and watched accounts in `config.toml` are a starting point; tune them once you see what comes back.
- **If episodes stop,** look at the Actions tab. A failed run shows the reason, and GitHub pauses schedules in repos that see no activity for 60 days (re-enable it there).
