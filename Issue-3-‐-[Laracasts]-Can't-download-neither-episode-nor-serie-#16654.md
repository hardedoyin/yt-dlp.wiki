# LARACASTS EXTRACTOR - REPAIR AFTER PAGE SOURCE RESTRUCTURE

## Issue Description and Requirements
The issue selected is https://github.com/yt-dlp/yt-dlp/issues/16654, which corresponds to a site-bug for the yt-dlp application.
yt-dlp ships dedicated extractors for Laracasts; a paid Laravel video-tutorial platform – covering both single episodes (LaracastsIE) and whole series (LaracastsPlaylistIE). Both extractors crash on every Laracasts URL with the same error as presented by the reporter:
TypeError: 'NoneType' object is not subscriptable
File "yt_dlp\extractor\laracasts.py", line 96, in _real_extract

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

NB: The reporter also did the upstream investigation: Laracasts has restructured how its Inertia.js page-data payload is shipped to the browser. The data used to be stored as an attribute value on a <div>; it is now stored as the inner text body of a <script> tag:
Before: <div id="app" data-page="${json}">…</div>
After: <script data-page="app" type="application/json">${json}</script>
The existing extractor still looks for the old <div id="app">, doesn't find it, and returns None. The issue is not OS-specific, it reproduces on every platform, and it should be fixed for all of them.


## Source Code Files
The fix was applied in a single file: yt-dlp/yt_dlp/extractor/laracasts.py. That file contains three classes, all of which are involved in the bug:
•	LaracastsBaseIE: (the abstract base) It owns the broken helper _get_prop_data and also provides _parse_episode. Both leaf extractors inherit from it.
•	LaracastsIE: (single-episode extractor) Its _real_extract calls _get_prop_data and indexes ['lesson'] on the result.
•	LaracastsPlaylistIE: (series-playlist extractor) Its _real_extract calls _get_prop_data and indexes ['series']. This is the call site shown in the original crash traceback (line 97 of the verbose trace).
Because both leaf classes share _get_prop_data via the base class, repairing that one method repairs both crashes simultaneously. No other file in the project needs to be touched, no test files need to be created, and no existing tests need to be updated.
The fix also depends on a helper that already exists in the parent class InfoExtractor (defined in yt_dlp/extractor/common.py): _search_json. This is yt-dlp's idiomatic helper for extracting JSON embedded inside a <script> tag, and it is what we switched to. We did not modify common.py - we only used a method it already exposes.

## Design of the Fix
The goal of this fix is to make _get_prop_data work against the new page layout, while keeping its method signature and its return shape exactly the same — so neither of the two _real_extract call sites needs to change.
The old _get_prop_data finds the JSON in three steps: locate <div id="app">, read its data-page attribute, parse the attribute value as JSON. After Laracasts's page restructure, the <div> no longer exists, and the JSON has moved into the body of a <script> tag. So the fix needs to locate that <script> tag and parse its body 
<img width="624" height="422" alt="Class_dg_before" src="https://github.com/user-attachments/assets/fa290a74-7a76-4649-912d-c4685d31d0e7" />
instead. This is further seen in the class diagram below:
![alt](url)


## Fix Source Code

### Observation: Vimeo to Mux CDN Migration

## Submit Fix