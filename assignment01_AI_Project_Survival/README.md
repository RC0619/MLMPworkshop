# Assignment 01 · AI Project Survival

## Automatic colourisation of the New York skyline

I used the pretrained ECCV 2016 and SIGGRAPH 2017 models to colourise an aerial photograph of New York City. The submitted result is the **SIGGRAPH 2017** prediction. The Empire State Building stands out against a warm yellow sky, while the buildings in the foreground remain dark. The light reflected on the water provides a useful detail to compare with the input.

The demo extracts the lightness channel from the photograph and uses each model to predict two colour channels. It combines these predictions with the original lightness at full resolution. The colours are estimates. A convincing sunset does not establish the original colour of the sky.

| Original photograph | SIGGRAPH 2017 result |
| --- | --- |
| [`images/NYC-Aerial-view-min.jpg`](evidence/input.jpg) | [`saved_siggraph17.png`](evidence/output.png) |
| ![New York skyline input](evidence/input.jpg) | ![Colourised skyline with golden light behind the Empire State Building](evidence/output.png) |

## Repository and environment

| Item | Details |
| --- | --- |
| Project | [RC0619/colorization-project](https://github.com/RC0619/colorization-project) |
| Base commit in my local checkout | [`f5f43b5133775feecbc75b4b3c9bedd61ddeda6c`](https://github.com/RC0619/colorization-project/tree/f5f43b5133775feecbc75b4b3c9bedd61ddeda6c) |
| Original implementation | [Richard Zhang and collaborators](https://github.com/richzhang/colorization) |
| Environment | Linux, VS Code terminal, Git, uv and Python 3.8.20 |
| Dependencies | [requirements.txt](https://github.com/RC0619/colorization-project/blob/f5f43b5133775feecbc75b4b3c9bedd61ddeda6c/requirements.txt) pins torch 2.4.1, numpy 1.23.5, scikit-image 0.21.0, matplotlib 3.7.3, Pillow 10.4.0 and ipython 8.12.3 |
| Entry point | [demo_release.py](https://github.com/RC0619/colorization-project/blob/f5f43b5133775feecbc75b4b3c9bedd61ddeda6c/demo_release.py) |
| Pretrained models | `colorizers/eccv16.py` and `colorizers/siggraph17.py` |
| Model input | `images/NYC-Aerial-view-min.jpg` in the working copy |
| Generated files | `saved_eccv16.png` and `saved_siggraph17.png` in the project root |
| Evidence pair | The NYC photograph as `evidence/input.jpg` and the SIGGRAPH 2017 prediction as `evidence/output.png` |

### Local change to the comparison figure

I checked the base commit with `git rev-parse HEAD` and compared my local script with the repository using `git diff -- demo_release.py`. I added this line immediately before `plt.show()` to save a copy of the four-panel comparison figure.

```python
plt.savefig("imgs_out/tree_comparison.png", dpi=300, bbox_inches="tight")
```

The script saves the individual ECCV 2016 and SIGGRAPH 2017 predictions earlier, using two `plt.imsave` calls. The extra line only saves the comparison figure. You can reproduce the submitted NYC image, `saved_siggraph17.png`, using the base commit without adding this line.

## How to run the project on Linux

> **Before you copy the commands, check your file paths.** Your project and photos may be in different folders on your computer. After cloning, run the setup and inference commands from the folder containing `demo_release.py` and `requirements.txt`. Use `pwd` to see your current location and `ls` to see the files there.
>
> In Steps 4 and 5, replace the example image path with the path to your own copy of the photo. Match the folder name, spelling, capital letters and extension exactly. On Linux, `images` and `imgs` are different folders, and `NYC.jpg`, `nyc.jpg` and `NYC.jpeg` are different filenames.

### Step 1. Download the project

Open a new folder outside your coursework repository in VS Code. Click **Terminal → New Terminal**. Run each command on its own line and keep the same terminal open.

```bash
git clone https://github.com/RC0619/colorization-project.git
cd colorization-project
```

Select the same base commit in the fresh clone. Check that the second command prints the hash listed above.

```bash
git checkout f5f43b5133775feecbc75b4b3c9bedd61ddeda6c
git rev-parse HEAD
```

### Step 2. Create and activate the virtual environment

```bash
uv python install 3.8.20
uv venv --python 3.8.20
source .venv/bin/activate
python --version
```

Check that the terminal shows `Python 3.8.20`.

### Step 3. Install the required packages

```bash
uv pip install -r requirements.txt
```

### Step 4. Add the New York photo

The photo is in the coursework folder. The model repository does not include it.

1. In the VS Code Explorer, open the `colorization-project` folder.
2. Create a folder called `images` next to `demo_release.py` if it does not already exist.
3. Copy [input.jpg](evidence/input.jpg) from the assignment's `evidence` folder into `images`.
4. To use the commands below unchanged, rename the copy to `NYC-Aerial-view-min.jpg`. You can also keep your own filename and adjust both commands. Leave the original in `evidence`.

Check the file from the terminal.

```bash
file images/NYC-Aerial-view-min.jpg
```

For the supplied photo, you should see `JPEG image data`. If the terminal cannot find the image, run `ls images` to check the exact filename. Replace `images` with your folder name if it differs.

### Step 5. Run the colourisation demo

```bash
python demo_release.py -i images/NYC-Aerial-view-min.jpg
```

The path after `-i` selects the input photo. If you kept the name `input.jpg` and put the copy in `imgs`, use this command instead.

```bash
python demo_release.py -i imgs/input.jpg
```

If the path contains spaces, put it in double quotes, for example `-i "images/New York.jpg"`. To reproduce the submitted result, use the same New York photograph even if you give the file a different name.

The demo runs both models on the CPU. The first run needs internet access to download any missing pretrained weights. The demo saves both results in the project folder and replaces any older files with the same names.

### Step 6. Open the results

```bash
ls -lh saved_eccv16.png saved_siggraph17.png
```

Check the modification times to make sure both files were updated during this run. Click each file in the VS Code Explorer.

| File | What to check |
| --- | --- |
| `saved_eccv16.png` | View the ECCV 2016 prediction and compare the colours of the sky and buildings. |
| `saved_siggraph17.png` | Compare this result with [output.png](evidence/output.png). Look for the Empire State Building in the centre and the water on the right. |

## Troubleshooting and peer verification

Cayetana Galan's first independent attempt failed. We later got the demo working together on the second computer. The [peer test](Peer_Reproduction.md) used a different photograph from the New York example.

**The file existed but Pillow could not open it.** We first corrected the image path. When Pillow still reported `PIL.UnidentifiedImageError`, we checked the size with `ls -lh` and the format with `file`. The file was about 147 KB. Although its name ended in `.jpeg`, Linux identified it as `ISO Media`. Pillow could not read that format in our environment. We used another readable image and ran the demo again. The image error disappeared and the program reached the display step. I added the file check in Step 4 so a reviewer can catch this problem before running the models.

**No image window appeared.** Matplotlib displayed a warning about the Agg backend. The demo saves both PNG files before it tries to open a window. We could check the results in VS Code using Step 6.

## AI assistance and verification

I used ChatGPT to interpret the image-loading error, suggest diagnostic commands and organise this README. I checked the file type in the terminal and verified that the retry passed the earlier failure point. ChatGPT initially suggested adding a save operation. Checking the published script showed that it already saves both predictions. I opened `saved_siggraph17.png` in VS Code to inspect the NYC result and documented which output to compare.
