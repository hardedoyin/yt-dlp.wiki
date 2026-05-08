# Issue Description & Requirements
Live FLV streams — most notably TikTok Live — were failing to download properly. When such a stream ended, the server closed the TLS connection abruptly without sending a proper close_notify alert, causing Python to raise an OSError or SSLError during the read operation.
Before implementing this fix, the download process treated this abrupt closure as a genuine network error and retried or failed entirely, leaving behind a .part file instead of finalizing the download. This was highly inconvenient for users recording live streams, as there was no clean way to recover the already-downloaded data.
This issue was reproduced consistently on TikTok Live streams and is tracked under Issue [#16583](https://github.com/yt-dlp/yt-dlp/pull/16583).


# Solution Overview
The fix intercepts the OSError/SSLError raised during a live stream read and treats it as an EOF (end-of-file) signal, rather than a genuine error, under a specific set of conditions. This allows the downloader to finalise the output file cleanly rather than abandoning it as a .part file.
The abrupt TLS close is interpreted as EOF only when all three of the following conditions are simultaneously met:
* 	The stream is marked as live (is_live is set in the info dict)
* 	At least some data has already been received (byte_counter > 0)
* 	No Content-Length header is present, indicating an unbounded/live stream

When these conditions are satisfied, a warning is reported to the user, and the download loop exits cleanly via a break, triggering normal file finalisation. If conditions are not met, the existing retry() path is followed unchanged, preserving all pre-existing behaviour.


C# hanges to the Source Code
The fix was applied to a single source file in the yt-dlp HTTP downloader.
Source code changes in **yt_dlp/downloader/http.py**
Inside the main download loop, within the OSError/SSLError exception handler, the following conditional block was added:


```
`if (`
    `info_dict.get('is_live')`
    `and byte_counter > 0`
    `and ctx.data.headers.get('Content-length') is None`
`):`
    `self.report_warning(`
        `f'Connection closed unexpectedly (treated as EOF): {err}')`
    `break`
`retry(err)
```


The key logic is straightforward: the three-condition guard ensures this special EOF handling is only triggered for live, unbounded streams where data has already been received — not for regular downloads or failed connections at the start of a stream. If any condition is false, control falls through to the existing retry(err) call.


# Compatibility & Testing
The fix is platform-independent and does not affect any non-live or bounded downloads. It was verified against TikTok Live streams that consistently reproduced the issue. Existing behavior for regular (non-live) HTTP downloads is completely unchanged since the guard conditions will not be satisfied in those cases.
The pull request was published as PR #16583 to the yt-dlp GitHub repository.
