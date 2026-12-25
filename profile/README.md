<p align="center">
  <a href="https://diction.one"><img src="https://raw.githubusercontent.com/DictionLabs/.github/main/profile/banner.png" width="100%" alt="Diction Labs. Say it. Send it. Diction, the voice keyboard for iPhone. Gateway, the server you run at home. Raccoon, transcription intelligence."></a>
</p>

**Diction Labs is a speech and language lab.** We research how spoken words become clean written text, and we build the models, the server and the iPhone keyboard that put it to use.

## Research

### Raccoon, a transcription intelligence model

A transcript is what you said. [Raccoon](https://huggingface.co/DictionLabs/Raccoon-0.6B) turns it into what you meant. The ums, repeats and false starts go, spoken corrections are applied, and the punctuation is fixed.

| Spoken | Raccoon |
|---|---|
| the the bakery opens at seven no sorry at eight on sundays | **The bakery opens at eight on Sundays.** |

| | |
|---|---|
| Languages | 16 |
| Size | 444 MB, runs on a plain CPU |
| Every word right, 480-case exam | **433 cases (90%)** |
| Same exam, the base model it started from | 96 cases (20%) |
| Every word right, 640 new cases kept away from training | **95%** |
| Training data | No recordings or transcripts from Diction users |
| License | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) |

Both exams cover all 16 languages. These scores count words only, not punctuation or capital letters. The [model page](https://huggingface.co/DictionLabs/Raccoon-0.6B) has the full results, the method and where Raccoon still slips. For commercial licensing, write to support@diction.one.

### Speech models

[Hugging Face](https://huggingface.co/DictionLabs) also has the speech models Diction runs on iPhones and home servers, converted or mirrored, with credit and licenses from the teams that trained them.

## Products

### Diction for iPhone

[Diction](https://diction.one) is a voice keyboard. Tap the mic, speak, and finished text lands in the app you are in. Under the mic is a full keyboard with autocorrect.

Your voice can stay on the iPhone, go to a server you run, or go to Diction Cloud. The first two are free, with no account and no word limits.

**[Get Diction on the App Store](https://apps.apple.com/app/id6759807364)**

### Diction Gateway

The [gateway](https://github.com/DictionLabs/Diction) connects the keyboard to a speech model on your own machine. It is open source under the MIT license and needs no graphics card. A Raspberry Pi 4 or 5 is enough.

```bash
git clone https://github.com/DictionLabs/Diction && cd Diction
docker compose --profile parakeet up -d
docker compose exec gateway gateway auth
```

The last command prints a QR code that pairs your phone. The [setup guide](https://github.com/DictionLabs/Diction#set-up-your-own-server) covers each step, and [Raccoon runs behind the gateway](https://github.com/DictionLabs/Diction/blob/main/docs/ai-cleanup.md) too.

## Contribute

Questions and ideas are welcome in [r/DictionLabs](https://www.reddit.com/r/DictionLabs) and in [issues](https://github.com/DictionLabs/Diction/issues). Pull requests are reviewed and credited. [Sponsors](https://github.com/sponsors/DictionLabs) support the open-source work.

[Website](https://diction.one) · [App Store](https://apps.apple.com/app/id6759807364) · [Hugging Face](https://huggingface.co/DictionLabs) · [Docker Hub](https://hub.docker.com/u/dictionlabs) · [Privacy](https://diction.one/privacy)
