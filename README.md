# Provins

Provins is an Eira relic for writing single-file AnimeStream providers.
The SDK lives in `lib/`. The host supplies its scrolls in memory and registers
the HTTP and DOM handlers before starting each runtime.

## Write a provider

Add a scroll under `providers/`. Its development manifest points at the SDK root.
For a separate project, declare the path to this repository in your own `essence.toml`.

```toml
[relics]
provins = { path = "../provins" }
```

Import `provins.network` for asynchronous GET and text POST, `provins.html`
for DOM operations, and `provins.models` for the result signs. Use
`htmlRelease(document)` once you have copied the data you need from a document.

The sample provider exposes these spells. Use `cast` for the name and
`castAsync` for the four long spells.

| Spell | Result |
| --- | --- |
| `providerName()` | `Text` |
| `search(query: Text)` | `Deck<SearchResult>` |
| `getAnimeEpisodeLink(aliasId: Text, dub: Truth)` | `Deck<Episode>` |
| `getStreams(episodeId: Text, dub: Truth, metadata: Maybe<Text>)` | `Deck<VideoStream>` |
| `getDownloadSources(episodeId: Text, dub: Truth, metadata: Maybe<Text>)` | `Deck<VideoStream>` |

## Show servers as they become available

With `tether provins.models;`, both `getStreams` and `getDownloadSources`
can send a batch before the next network request. For example, if your
`extractStreams` spell returns a deck for one server, use this inside the spell:

```eira
server ~~ servers {
    bind batch = bide extractStreams(server);
    emitStreams(batch);
}
bind remaining: Deck<VideoStream> = [];
release remaining;
```

The app appends each batch. Return only streams you have yet to emit.
Returning an empty deck finishes the request when all results were emitted.
Providers can also return the entire deck without calling `emitStreams`.
Keep request state local and await all extraction work before returning.
Overlapping stream requests can run in separate runtimes.

## Try the catalog

From the repository root, check the provider with a CLI that supports relic roots.

```sh
eira providers/catalog.eira --no-run
```

To serve the sample pages locally, place your own video at
`examples/catalog/arrival.mp4` and run the following command.

```sh
python -m http.server 8080 --bind 127.0.0.1 --directory examples/catalog
```

Search for `moon` to find the example series. The provider uses loopback, so
the host runtime and server must run on the same machine.

From AnimeStream's Flutter package, run the integration test with an absolute
path to this checkout. The test starts its own server and checks the returned
URLs without playing media.

```sh
flutter test --dart-define=PROVINS_ROOT=/path/to/provins test/provins_catalog_test.dart
```
