# Subdomain Cloud

A single-page visualiser for subdomain lists. It sorts subdomains into categories based on their names and shows them as a clickable bubble map with a searchable table.

It is one HTML file with no dependencies or build step. Your list is read in the browser and is not sent anywhere.

![Results page: category bubbles, statistics and the subdomain table](screenshots/results.png)

## Usage

### 1. Collect subdomains

Requires [subfinder](https://github.com/projectdiscovery/subfinder).

```bash
DOMAIN="yourtargetdomain.com"
subfinder -d "$DOMAIN" -all -silent | sort -u | tee "all_subs.txt"
```

![Running subfinder in a terminal](screenshots/subfinder.png)

Any text file with one subdomain per line also works.

### 2. Upload it for visualising

Open `subs_cloud.html` in a browser, then pick `all_subs.txt` or drop it on the page.

![Upload page](screenshots/upload.png)

To load the list automatically instead, put `all_subs.txt` next to `subs_cloud.html` and run this in that folder:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Then open <http://127.0.0.1:8080/subs_cloud.html>.

## Features

- Bubble map and statistics by category; click a category to filter the table
- Filters for name, category, environment (staging, dev, production and so on) and scope
- Sortable table
- Duplicates, URL prefixes, wildcards and terminal colour codes are cleaned up on load

## Adapting it to a target

Edit the `SETTINGS` block at the top of the script in `subs_cloud.html`:

| Setting | Purpose |
| --- | --- |
| `FILE` | List to load automatically |
| `IN_SCOPE` | Exact hosts to tag as in scope |
| `RULES` | Category patterns; the first match wins |
| `ENVS` | Environment patterns; the first match wins |

`IN_SCOPE` and some of the `RULES` are currently set up for LaunchDarkly, so change them for other targets.

Categories are guesses from the name only. They do not prove what a host does, and the scope tag does not replace the programme's own scope page.

## Future work

- [ ] Test the subdomain splitting logic on more targets
- [ ] Add insights for each category about things to try
- [ ] Load a subdomain's page for a quick glance

## Responsible use

Only test assets you have permission to test, and follow the programme's rules.
