# radio-stations

Live lists for the "הרדיו שלנו" app. Every phone downloads these on launch, so fixing a dead stream here fixes it everywhere without reinstalling.

Before pushing a change, check every URL from the app repo:

    node tools/check-streams.mjs https://raw.githubusercontent.com/eyalbs9/radio-stations/main/stations.json

(or a local path). A file that fails validation is ignored by the app, which keeps its last good copy.