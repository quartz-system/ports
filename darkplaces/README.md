# DarkPlaces port

The [upstream revision](https://gitlab.com/xonotic/darkplaces/-/commit/d93f9c4292039354a2b8d40d11bc386891e55fe5) is pinned by archive digest in the darkplaces recipe and this series. The upstream source includes COPYING and individual file notices. The archive contains engine sources only.

1. 01-platform.patch adapts filesystem paths, signal handling, PNG jumps and dedicated startup. Unsupported advisory locks and ambient dynamic loading fail. It also removes a host signal header from the null video backend.
2. 02-headless.patch adds the Quartz platform adapters, scoped imports and a Makefile using upstream object lists. Its shutdown wrapper reports how many frames ran before the engine exited.
3. 03-client.patch adds the xonotic target, Quartz video and input, linked graphics entry points and raw DEFLATE decoding. Both targets share one import list. The headless plan leaves the optional display, input, audio and saves unbound.

These are local changes. Keep the patches here as the single source for the recipe and diagnostics. Run `../recipes/check --darkplaces` from this checkout to verify the exported sources and execute the same packed file on Linux and native Quartz. No map, music or game data is included.
