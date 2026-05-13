# LARACASTS EXTRACTOR - REPAIR AFTER PAGE SOURCE RESTRUCTURE

## Issue Description and Requirements

The issue selected is https://github.com/yt-dlp/yt-dlp/issues/16654, which corresponds to a site-bug for the yt-dlp application.

yt-dlp ships dedicated extractors for Laracasts; a paid Laravel video-tutorial platform – covering both single episodes (LaracastsIE) and whole series (LaracastsPlaylistIE). Both extractors crash on every Laracasts URL with the same error as presented by the reporter:

TypeError: 'NoneType' object is not subscriptable

File "yt_dlp\extractor\laracasts.py", line 97, in _real_extract

We also ran a verbose trace against the URL https://laracasts.com/series/laravel-from-scratch-2026/ and found that the crash happens immediately after the page is downloaded as seen below:

PS C:\Users\ishol\OneDrive\Desktop\CES\yt_dlp> python -m yt_dlp -v "https://laracasts.com/series/laravel-from-scratch-2026/"

[debug] Command-line config: ['-v', 'https://laracasts.com/series/laravel-from-scratch-2026/']

[debug] Encodings: locale cp1252, fs utf-8, pref cp1252, out utf-8, error utf-8, screen utf-8 

[debug] yt-dlp version stable@2026.03.17 from yt-dlp/yt-dlp [04d6974f5] (source) 

[debug] Lazy loading extractors is disabled 

[debug] Git HEAD: c8695f52a 

[debug] Python 3.14.0 (CPython AMD64 64bit) - Windows-11-10.0.26200-SP0 (OpenSSL 3.0.18 30 Sep 2025) 

[debug] exe versions: none 

[debug] Optional libraries: certifi-2026.04.22, requests-2.33.1, sqlite3-3.50.4, urllib3-2.6.3 

[debug] JS runtimes: none 

[debug] Proxy map: {} 

[debug] Request Handlers: urllib, requests 

[debug] Plugin directories: none 

[debug] Loaded 1864 extractors 

[laracasts:series] Extracting URL: https://laracasts.com/series/laravel-from-scratch-2026/ 

[laracasts:series] laravel-from-scratch-2026: Downloading webpage 

ERROR: 'NoneType' object is not subscriptable 

Traceback (most recent call last): 

  File "C:\Users\ishol\OneDrive\Desktop\CES\yt_dlp\yt_dlp\YoutubeDL.py", line 1698, in wrapper 

    return func(self, *args, **kwargs) 

  File "C:\Users\ishol\OneDrive\Desktop\CES\yt_dlp\yt_dlp\YoutubeDL.py", line 1833, in __extract_info 

    ie_result = ie.extract(url) 

  File "C:\Users\ishol\OneDrive\Desktop\CES\yt_dlp\yt_dlp\extractor\common.py", line 763, in extract 

    ie_result = self._real_extract(url) 

  File "C:\Users\ishol\OneDrive\Desktop\CES\yt_dlp\yt_dlp\extractor\laracasts.py", line 97, in _real_extract 

    series = self._get_prop_data(url, display_id)['series'] 

             ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^ 

TypeError: 'NoneType' object is not subscriptable


The helper _get_prop_data, which reads the embedded page-data JSON from the HTML, returns None.

NB: The reporter did the upstream investigation: Laracasts has restructured how its Inertia.js page-data payload is shipped to the browser. The data used to be stored as an attribute value on a ``<div>``; it is now stored as the inner text body of a <script> tag:

Before: ``<div id="app" data-page="${json}">…</div>``

After: <script data-page="app" type="application/json">${json}</script>

The existing extractor still looks for the old `<div id="app">`, doesn't find it, and returns None. The issue is not OS-specific, it reproduces on every platform, and it should be fixed for all of them.


## Source Code Files

The fix was applied in a single file: yt-dlp/yt_dlp/extractor/laracasts.py. That file contains three classes, all of which are involved in the bug:

•	LaracastsBaseIE: (the abstract base) It owns the broken helper _get_prop_data and also provides _parse_episode. Both leaf extractors inherit from it.

•	LaracastsIE: (single-episode extractor) Its _real_extract calls _get_prop_data and indexes ['lesson'] on the result.

•	LaracastsPlaylistIE: (series-playlist extractor) Its _real_extract calls _get_prop_data and indexes ['series']. This is the call site shown in the original crash traceback (line 97 of the verbose trace).

Because both leaf classes share _get_prop_data via the base class, repairing that one method repairs both crashes simultaneously. No other file in the project needs to be touched, no test files need to be created, and no existing tests need to be updated.

The fix also depends on a helper that already exists in the parent class InfoExtractor (defined in yt_dlp/extractor/common.py): _search_json. This is yt-dlp's idiomatic helper for extracting JSON embedded inside a <script> tag, and it is what we switched to. We did not modify common.py - we only used a method it already exposes.

## Design of the Fix

The goal of this fix is to make _get_prop_data work against the new page layout, while keeping its method signature and its return shape exactly the same — so neither of the two _real_extract call sites needs to change.

The old _get_prop_data finds the JSON in three steps: locate `<div id="app">`, read its data-page attribute, parse the attribute value as JSON. After Laracasts's page restructure, the <div> no longer exists, and the JSON has moved into the body of a <script> tag. So the fix needs to locate that <script> tag and parse its body instead. This is further seen in the class diagram below:


<img width="624" height="422" alt="Class_dg_before" src="https://github.com/user-attachments/assets/fa290a74-7a76-4649-912d-c4685d31d0e7" />


The obvious-looking approach is to swap one DOM helper for another — for example, get_element_by_attribute('data-page', 'app', webpage) — and parse what it returns. We rejected this approach for a specific reason: get_element_by_attribute decodes HTML entities (`&gt; → >, &amp; → &, &quot; → "`) on the inner text of the element it returns. That is the right behaviour for a normal HTML element, but it is wrong for <script type="application/json">, whose body must be passed through byte-for-byte. 

The Laracasts payload contains long course descriptions and code snippets with HTML-encoded characters inside JSON string literals. Once `&gt`; is silently rewritten to > inside one of those strings, the JSON parser hits an unexpected character and json.loads raises an error. The chain collapses back to None, and we are no better off than we started.

So, the fix must extract the <script> body without HTML entity decoding. The right tool for that is the existing _search_json helper on InfoExtractor. It does exactly what we need: it uses a raw regular expression to extract the text between a start_pattern and an end_pattern, parses the captured group as JSON, and raises a clear ExtractorError if anything fails — much better than the silent None of the old code.


<img width="709" height="488" alt="Class_dg_after" src="https://github.com/user-attachments/assets/8c740e7a-ce39-4254-9ed4-a8c36b2b1972" />



## Fix Source Code

The fix has three small parts in the same file (yt_dlp/extractor/laracasts.py) with details below:

a.	Remove imports that are no longer used: 

The top-level import json and two helpers from ..util (extract_attributes, get_element_html_by_id) were used only by the broken extraction chain. After the rewrite, the json module was no longer referenced anywhere in the file, and the two utility helpers were no longer called. We dropped all three from the import block so the file stays lint-clean as seen below:


<img width="468" height="125" alt="Source_a" src="https://github.com/user-attachments/assets/f5d8559e-84dd-4f7a-ae69-d62c94a84cf9" />



b.	Rewrite the body of _get_prop_data: 

The old body which looked up the `<div id = “app”>` and parsed its attribute, is replaced with a single call to _search_json as seen in the lines of codes below:


<img width="468" height="94" alt="Source_b" src="https://github.com/user-attachments/assets/5a2ed25b-c185-401b-964f-547416eaf4d5" />

The start_pattern r’<script[^>]*\bdata-page=”app”[^>]*>’ matched the container in an attribute-order-tolerant way (so it work whether the page renders <script data=”app” type=”application/json”> or <script type=”application/json” data-page=”app”). 

The \b word boundary prevents accidental matches like data-pages="app". The end_pattern r'</script>' bounds the capture. _search_json parses the captured group, and .get('props') extracts the same key the old code did. The return shape is preserved.


c.	Everything else stays the same: 

LaracastsIE, LaracastsPlaylistIE, their _VALID_URL regexes, their _TESTS blocks, and their _real_extract methods are unchanged. _parse_episode is also unchanged.


### Example Result

After applying the fix, the same command that previously crashed with an "ERROR: 'NoneType' object is not subscriptable" now resolves the series cleanly as seen below:

PS C:\Users\ishol\OneDrive\Desktop\CES\yt_dlp> python -m yt_dlp -v "https://laracasts.com/series/laravel-from-scratch-2026/"

[debug] Command-line config: ['-v', 'https://laracasts.com/series/laravel-from-scratch-2026/']

[debug] Encodings: locale cp1252, fs utf-8, pref cp1252, out utf-8, error utf-8, screen utf-8 

[debug] yt-dlp version stable@2026.03.17 from yt-dlp/yt-dlp [04d6974f5] (source) 

[debug] Lazy loading extractors is disabled 

[debug] Git HEAD: c8695f52a 

[debug] Python 3.14.0 (CPython AMD64 64bit) - Windows-11-10.0.26200-SP0 (OpenSSL 3.0.18 30 Sep 2025) 

[debug] exe versions: none 

[debug] Optional libraries: certifi-2026.04.22, requests-2.33.1, sqlite3-3.50.4, urllib3-2.6.3 

[debug] JS runtimes: none 

[debug] Proxy map: {} 

[debug] Request Handlers: urllib, requests 

[debug] Plugin directories: none 

[debug] Loaded 1864 extractors 

[laracasts:series] Extracting URL: https://laracasts.com/series/laravel-from-scratch-2026/ 

[laracasts:series] laravel-from-scratch-2026: Downloading webpage 

[download] Downloading playlist: Laravel From Scratch (2026 Edition) 

[laracasts:series] Playlist Laravel From Scratch (2026 Edition): Downloading 0 items 

[download] Finished downloading playlist: Laravel From Scratch (2026 Edition)


The TypeError is gone. The series title — Laravel From Scratch (2026 Edition) — is correctly extracted, which proves the JSON payload is being parsed cleanly and _real_extract is reaching its downstream playlist-construction logic. 

The Downloading 0 items line at the end is the visible effect of a separate bug we noticed during testing (described in the Observation), not a regression from this fix.

Lint python -m ruff check yt_dlp/extractor/laracasts.py, and python -m unittest test.test_all_urls passes its full 14-test suite.


### Observation: Vimeo to Mux CDN Migration

While testing the fix against the live page, we noticed that Laracasts has also migrated the underlying video CDN from Vimeo to Mux. Every episode in the test series now carries a _muxPlaybackId_ field; none carry the older vimeoId field that _parse_episode looks for. The existing guard if not traverse_obj(episode, 'vimeoId'): self.raise_login_required(...) therefore fires for every episode (paid or free), and yt-dlp's playlist machinery silently skips each one - which is why the run above ends with Downloading 0 items.

This is a separate, larger defect that requires its own fix (Mux HLS URL construction with signed playback tokens) and is out of scope for this PR. It was reported in the follow-up and should be treated as a new issue.


## Submit Fix

The pull request was submitted to the upstream repository https://github.com/yt-dlp/yt-dlp and can be seen at: https://github.com/yt-dlp/yt-dlp/pull/16669. The PR title follows [ie/laracasts] Fix prop data extraction after page restructure.

<img width="468" height="24" alt="Submit" src="https://github.com/user-attachments/assets/40c9d614-8c2c-4cce-8815-d78e05f81f77" />

The PR body explains the structural change in Laracast’s page as seen in the comment section of the link: https://github.com/yt-dlp/yt-dlp/issues/16654. 

After providing the fix, we also included a heads-up on a new issue (not included in the initial problem issue) which arose from the migration of the video content delivery network from Vimeo to Mux.
