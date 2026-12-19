# Peer reproduction · Image colourisation

| Item | Record |
| --- | --- |
| Reviewer | Cayetana Galan |
| Repository reviewed | [RC0619/colorization-project](https://github.com/RC0619/colorization-project) |
| Independent attempt | **FAIL**. Cayetana needed help to complete the first run using the README. |
| Failed step | Loading the input photograph for inference. |
| Feedback from the test | The instructions needed a usable example image, a way to check its format and directions for finding the new output when no window opens. |
| Assisted retry | **Successful** after troubleshooting. This was an assisted run. The first attempt remains recorded as FAIL. |

## What happened on the second computer

The first command could not find the input image at the specified path. Once the file was located, Pillow could not decode `swan.jpeg`. The Linux `file` command identified it as ISO Media. A different file, `swans.jpeg`, loaded successfully and the program reached the plotting step. Matplotlib then reported that the Agg backend could not display the figure.

## What I changed in the README

| Step | Information the reviewer needed | Change |
| --- | --- | --- |
| Set up the project | A reproducible Python environment | I listed the published commit and the uv commands for a fresh Python 3.8.20 environment. |
| Locate the photograph | A usable input on another computer | I explained how to copy the submitted New York photo from `evidence/input.jpg` to `images/NYC-Aerial-view-min.jpg` and check its format with `file`. |
| Find the new result | A way to verify the output without a preview window | I listed both PNG filenames, added a modification time check and identified `saved_siggraph17.png` as the image to compare with `evidence/output.png`. |

The peer test used a different photograph from the New York example in the submission. The assisted retry confirmed that inference worked on the second computer. We did not count it as an independent pass for the revised README.
