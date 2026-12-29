# Tech Map (tech_cloud)

[繁體中文](README.md) | English

**Version: v1.2.1**

A drifting node graph that shows how modern technology was built up layer by layer, from 1945 to 2023: 174 technologies and 264 links. The interface and the data are in Traditional Chinese.

![After selecting "CPU", related technologies gather around it](docs/screenshot.png)

## Features

- **Trace the lineage**: click a technology and its related nodes gather around it, with lists of what it was built on and what it led to
- **Ordered by year**: earliest at the top, latest at the bottom, scroll to browse
- **Hardware and software side by side**: hardware on the left, the interface layer in the middle, software on the right, or switch to a merged view
- **Search and filter**: search by name, or show one area only
- **Works on phones**: touch controls and a layout that adapts

## How to use

No installation and no network needed. Download it and open `index.html` in a browser, keeping `data.js` in the same folder.

```bash
git clone https://github.com/smashcldew/tech_cloud.git
```

## Adding a technology

All the data is in `data.js`, so `index.html` never needs to change:

1. Add a row to `NODES`: `[id, name, area, category, year, description]`
2. Add the relation to `LINKS`: `[id it builds on, id it led to]`

There are three areas: `hw` (hardware), `bridge` (interface layer) and `sw` (software). Categories are defined in `CATS` in the same file.

## Built with

`HTML` `CSS` `JavaScript` `Canvas`

Repulsion, attraction and drift come from a force-directed algorithm written for this project, with no external libraries.

## Files

| File | Contents |
| --- | --- |
| `index.html` | Display, animation and interaction |
| `data.js` | Technologies, links and categories |
