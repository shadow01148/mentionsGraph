PCC Atlas (mentionsGraph)

Viewer: sigma.js 3 + graphology build from
https://github.com/jthrilly/InteractiveVis (network-src, built into network/).
One deviation from that build: CSS image urls are relative ("images/...")
instead of root-absolute ("/images/...") so icons work under the
/mentionsGraph/ subpath. To update the viewer, rebuild network-src there
with that change and re-copy network/index.html, network/assets/ and the
needed network/images/ files here. Do not edit assets/ by hand.

Data/config format is unchanged from the old InteractiveVis template:
config.json points at data.json (Gephi sigmaexporter export). Serve this
folder over http (GitHub Pages does; locally: python -m http.server) --
the viewer fetches config.json/data.json, so file:// alone will not load
the separate data file.

Old viewer (sigma 0.1, jQuery, fancyBox) removed.
