# Research map

An interactive map of my papers: https://f1kidd.github.io/research-map/

Built with Yiqing Xu's [research-map](https://github.com/xuyiqing/research-map) template (MIT license).

To change the map, edit one of these files and commit to `main`. The page rebuilds itself in a minute or two.

- `papers.yaml`: the papers, with authors, venue, link and abstract
- `themes.yaml`: the theme bubbles, and which papers sit in each
- `links.yaml`: the links drawn between papers, each with a short label
- `places.yaml`: where each study is set, for the Places view

To build it locally: `pip install pyyaml`, then `python build.py`, and open `site/index.html`.
