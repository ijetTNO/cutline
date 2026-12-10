# Cutline

A video editor that runs in your browser: a multi-track timeline, titles, color looks, transitions, audio, and MP4 export.

**Open it:** https://ijettno.com/cutline/

## Live text and maps

In the **Live** tab you can add text that fills in with each viewer's own info when they watch your link:
`{battery}`, `{charging}`, `{time}`, `{day}`, `{date}`, `{address}`, `{street}`, `{city}`, `{region}`, `{country}`, `{postcode}`, `{coords}`, `{device}`, `{browser}`, `{timezone}`.
Type them into any text clip, then style and animate it like normal text.

**Map with an arrow** adds a Google Maps view of where the viewer is, with a pin, a bouncing arrow and a label.

Viewer info is read on the viewer's own device and only shown on their screen. Nothing is sent to the person who made the video.
Location only appears if the viewer taps Allow when their browser asks; until then it uses the city from their time zone.
To name the street, the viewer's coordinates go to OpenStreetMap's address lookup, and the map is a Google Maps embed.

## Making a link

Click **Make link**. The first time, connect GitHub with a fine-grained token that has **Contents: Read and write** on this repository.
Cutline renders the video, uploads it to `v/`, and gives you a link like `https://ijettno.com/cutline/watch?v=abc123`.
`watch.html` is the plain video page those links open.
