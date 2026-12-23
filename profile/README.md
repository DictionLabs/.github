<p align="center">
  <a href="https://diction.one"><img src="https://raw.githubusercontent.com/DictionLabs/.github/main/profile/banner.png" width="100%" alt="Diction Labs. Say it. Send it. Diction, the voice keyboard for iPhone. Gateway, the server you run at home. Raccoon, transcription intelligence."></a>
</p>

Hi, I'm Ondrej. Diction Labs is where I build [Diction](https://diction.one), an iPhone keyboard you can talk to, along with the server and the models behind it. I wanted to say a message once and send it without fixing it first.

## The keyboard

Tap the mic, say what you mean, and the text lands in the app you're in. Under the mic is a full keyboard with autocorrect, so you can type the parts you'd rather not say out loud.

You choose where your voice goes. It can stay on your iPhone, go to a server you run, or go to Diction Cloud. The first two are free, with no account and no word limits.

**[Get Diction on the App Store](https://apps.apple.com/app/id6759807364)**

## The server

The [Diction gateway](https://github.com/DictionLabs/Diction) connects the keyboard to a speech model on your own machine. It's open source under the MIT license. You don't need a graphics card, and a Raspberry Pi 4 or 5 will do.

```bash
git clone https://github.com/DictionLabs/Diction && cd Diction
docker compose --profile parakeet up -d
docker compose exec gateway gateway auth
```

The last command prints a QR code. Scan it in the app, type in your server's address, and your phone is connected. If you also run Ollama, or anything else that speaks the OpenAI API, the gateway can use it to tidy your dictation. The [setup guide](https://github.com/DictionLabs/Diction#set-up-your-own-server) takes it step by step.

## The model

[Raccoon](https://huggingface.co/DictionLabs/Raccoon-0.6B) is a transcription intelligence model. It turns what you said into what you meant. The ums, repeats and false starts go, your corrections stay, and the punctuation gets fixed.

| What you say | What you get |
|---|---|
| the the bakery opens at seven no sorry at eight on sundays | **The bakery opens at eight on Sundays.** |

I made up the sentence on the left. The one on the right is what Raccoon gave back, unedited.

It works in 16 languages, and the whole model is a 444 MB file that runs on a plain CPU. I kept an exam of 480 cases locked away until it was finished. Raccoon got every word right in **432 of them, or 90%**. Punctuation and capital letters didn't count. The [model page](https://huggingface.co/DictionLabs/Raccoon-0.6B) shows a miss as well, and you can [run Raccoon behind the gateway](https://github.com/DictionLabs/Diction/blob/main/docs/ai-cleanup.md).

No Diction user's recordings or transcripts went into it. Raccoon is free for non-commercial use under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Want it at work or in a product? Write to support@diction.one.

The speech models Diction runs on your phone are on [Hugging Face](https://huggingface.co/DictionLabs) too, with credit to the people who trained them.

## Come say hi

Stuck on setup, or missing something? Ask in [r/DictionLabs](https://www.reddit.com/r/DictionLabs) or [open an issue](https://github.com/DictionLabs/Diction/issues). Pull requests are welcome, and thank you to everyone who has already sent one. If Diction saves you some typing, you can [sponsor the work](https://github.com/sponsors/DictionLabs).

[Website](https://diction.one) · [App Store](https://apps.apple.com/app/id6759807364) · [Hugging Face](https://huggingface.co/DictionLabs) · [Docker Hub](https://hub.docker.com/u/dictionlabs) · [Privacy](https://diction.one/privacy)
