# Version 66 regression check

Validated using Chromium at 390x844 and 1440x900. Navigation and account actions are mocked; YouTube playback/sound and actual email delivery were not verified. Location coordinates were simulated. Passing functional checks are not user-tested UX or conversion ratings. Existing V65 records and geographic overlays were retained; no production data pipeline changes.

## Changes
- Town finder replaces guest registration/sample-email detour.
- Member decisions first; 12-reel shelf and usable mobile playback navigation; My Block practical questions with Tuscaloosa official sources only; consolidated Weekly button.
- Existing source attribution and donation links retained.

## Browser check output

```
PASS 390 guest hero and talk link
PASS 390 no unrelated stories
PASS 390 town finder no wall
PASS 390 Auburn guest browse
PASS 390 follow requires account
PASS 390 simulated location opens Tuscaloosa
PASS 390 guest remains signed out
PASS 390 mission route
PASS 390 member local decisions first
PASS 390 first story visible
PASS 390 weekly one-click on/off
PASS 390 12 reel shelf
PASS 390 shelf opens reels
PASS 390 reel next works
PASS 390 five block questions
PASS 390 official resource
PASS 390 maps opens
PASS 390 no horizontal overflow
PASS 390 no JS errors
PASS 1440 guest hero and talk link
PASS 1440 no unrelated stories
PASS 1440 town finder no wall
PASS 1440 Auburn guest browse
PASS 1440 follow requires account
PASS 1440 simulated location opens Tuscaloosa
PASS 1440 guest remains signed out
PASS 1440 mission route
PASS 1440 member local decisions first
PASS 1440 first story visible
PASS 1440 weekly one-click on/off
PASS 1440 12 reel shelf
PASS 1440 shelf opens reels
PASS 1440 reel next works
PASS 1440 five block questions
PASS 1440 official resource
PASS 1440 maps opens
PASS 1440 no horizontal overflow
PASS 1440 no JS errors

mobile swipe How close could a data center be to homes? -> A Stillwater home can now be rented by the night
390 map headings ['Maps', 'Median household income, 2024', 'States, highest first']
390 map mode controls ['Community data', 'Local government']
1440 map headings ['Metrics', 'Maps', 'Median household income, 2024', 'States, highest first']
1440 map mode controls ['Community data', 'Local government']

```
