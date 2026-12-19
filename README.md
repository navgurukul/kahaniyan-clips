# Kahaniyan narration clips

Story narration for [Kahaniyan](https://github.com/navgurukul/kahaniyan), NavGurukul's free, offline moral-stories app
for children. The app ships the first story's clips and downloads each other story's clips the first time it is
opened, from GitHub Pages (`https://navgurukul.github.io/kahaniyan-clips/`), then keeps them on the phone.

`hi/` and `en/` hold one Opus clip per sentence, moral, question and answer, named `<clip>.<hash>.ogg`. The hash
changes when a clip is made again, so phones never keep an old copy. The app's `audio/clips.csv` says which file each
clip is and what it says. Files are written here by the app's `tools/make_audio.py`; don't edit them by hand.

## Licence

Hindi clips were made with AI4Bharat's **IndicF5** (https://huggingface.co/ai4bharat/IndicF5, MIT) and English clips
with Resemble AI's **Chatterbox** (https://huggingface.co/ResembleAI/chatterbox, MIT), on NavGurukul's own computer,
from a short recording of a person who agreed to this use of their voice. Chatterbox adds an inaudible mark that says
the sound was machine-made. No child's voice is in this repo. The stories are NavGurukul's own retellings.
