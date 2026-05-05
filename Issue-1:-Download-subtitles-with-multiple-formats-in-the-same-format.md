# Subtitles duplicated format for same language

## 1) Issue Description & Requirements

The issue selected is <https://github.com/yt-dlp/yt-dlp/issues/16475>, which corresponds to an enhancement for the yt-dlp application.

This application allows downloading subtitles for a video in different languages, but there are cases where the same language can have multiple subtitles (for example, normal English subtitles and SDH subtitles, which are useful for deaf people).

The current application only downloads one subtitle per language, even if it is in a different format, and the request was to allow the system to download all of them.

### Example

When simulating a case where multiple subtitles for the same language exist, the system lists them correctly:

<img width="886" height="372" alt="imagem" src="https://github.com/user-attachments/assets/0ae7144c-ce9d-4ed2-84b2-6b274f0ac866" />

However, the download task only downloads one of them:

<img width="886" height="237" alt="imagem" src="https://github.com/user-attachments/assets/e657e04c-5993-429f-b5c5-d16c102d3062" />

<img width="886" height="265" alt="imagem" src="https://github.com/user-attachments/assets/0b9dae9e-784e-41ab-ac3c-d8a9a36cd1ad" />

The issue is independent of the operating system, so it can be reproduced on all platforms and should be fixed for all of them.

To test this issue in a reproducible way, we set up a local environment that mirrors the real scenario: we created a small HLS test manifest with two English subtitle tracks (regular and SDH), served the files through a local HTTP server (`python.exe -m http.server 8080`), and then ran yt-dlp against `http://127.0.0.1:8080/demo.m3u8` to validate the behavior end-to-end. We chose this approach to avoid relying on the example URLs from the issue description, which are external and did not let us reproduce the case.

So, the user story for this enhancement would be:

As a user interested in downloading subtitles for a video that contains more than one subtitle for a language, I want to be able to download more than one subtitle, using the best extension.

## 2) Source Code Files

The fix was applied in `yt-dlp/YoutubeDL.py`.

<img width="886" height="502" alt="imagem" src="https://github.com/user-attachments/assets/4de8024e-90cd-470d-8522-9520ba9e0e57" />

Also, a new test case was added to `yt-dlp/test/test_YoutubeDL.py`.

<img width="659" height="334" alt="imagem" src="https://github.com/user-attachments/assets/ad620dfb-ac1f-450d-aab3-e28622e9afa9" />

## 3) Design of the Fix

The objective of this enhancement is to allow downloading multiple subtitles for the same language, so the focus was only on changing the portion of the code that identifies the list of subtitles to download.

The file that manages this is `YoutubeDL.py`, in its `process_subtitles` method, so the code was modified there.

It was easy to identify that even though the system retrieves several subtitles, it was choosing only one using the assignment `formats[-1]`.

So the focus was on changing the cardinality of the format selection and the renaming of multiple subtitles for the same language.

The old algorithm corresponds to this diagram:

<img width="867" height="1044" alt="imagem" src="https://github.com/user-attachments/assets/8742ded7-e699-426e-9c32-78b30120efb9" />

And the new one corresponds to:

<img width="876" height="1459" alt="imagem" src="https://github.com/user-attachments/assets/a9b4ec5e-c28a-4fa7-b35f-721f6c755da9" />

## 4) Fix Source Code

The fix starts by creating a new function that will be used to generate different names for multiple subtitles of the same language:

<img width="629" height="170" alt="imagem" src="https://github.com/user-attachments/assets/5d425154-6ed4-4ec4-82b3-d4d21a1a3737" />

### Example result

<img width="886" height="275" alt="imagem" src="https://github.com/user-attachments/assets/c5c7c41b-4ea5-4922-88c3-ef042d4fa0ba" />

In the previous version of the code, instead of `selected_formats`, which is a collection, there was a simple variable `f` containing a single value and not a list.

That is what caused only one subtitle to be downloaded, because even though several formats were retrieved, as in the example from the GitHub issue where two VTT files were fetched, only the last one was used. The code used `f = formats[-1]` instead of the collection `selected_formats`, as can be seen next:

<img width="886" height="426" alt="imagem" src="https://github.com/user-attachments/assets/77262c7e-7b45-48bc-9567-22bcc5d76a02" />

Finally, the new function `_next_sub_lang` is used to give different names to the multiple subtitles for the same language using indexes. For example, if for the `en` language there are 3 subtitles, they will be named `en`, `en-1`, and `en-2`.

<img width="648" height="138" alt="imagem" src="https://github.com/user-attachments/assets/86f81eee-8a3d-4c58-840f-8fa6fe41a855" />

<img width="1441" height="1299" alt="imagem" src="https://github.com/user-attachments/assets/7eeedb63-75fe-4439-9231-7fd45f30c4ce" />
<img width="927" height="1165" alt="imagem" src="https://github.com/user-attachments/assets/7ca9ab50-27db-4362-a3b8-7e486a4ef2af" />


## 5) Submit Fix

The pull request has been submitted and can be found at:

<https://github.com/yt-dlp/yt-dlp/pull/16488>

They did not accept our pull request as instead of handling the subtitles list where more than one can have the same language they prefered to fix it before , for that approach once the media is download they use different name for the duplicates (like "en" and "en-sdh") so the issue will not happen when the subtitles are being processed. So, the solution itself proposed by them is not very different than our but the place where to apply is (they applied the same solution but on a step previous than us).