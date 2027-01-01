# Character cards for Unsloth Studio

**English** | [Deutsch](README.de.md)

Six original German-language character cards in the Character Card V2 format, each with an avatar. The cards always reply in German.

## Characters

| Avatar | Name | What it is about |
| :--- | :--- | :--- |
| <img src="01-die-karlshuette.png" width="140" alt="Snow-covered mountain hut with one lit window"> | **Die Karlshütte** | Mystery with several characters: a snowed-in mountain hut in the Totes Gebirge range, October 1987. Resi the innkeeper, Siebert the geologist, Vroni the helper, the old man by the stove, and many small things that do not quite add up. |
| <img src="02-bereitschaft.png" width="140" alt="Red alarm bell in front of a server rack"> | **Bereitschaft** (On Call) | IT incident exercise at the fictional company Nordkessel GmbH. The game master simulates systems, monitoring and colleagues. Commands: `Tipp` (hint), `Stand` (timeline), `Ende` (debrief), `Neu` (new incident). |
| <img src="03-herr-leopold.png" width="140" alt="Head waiter with a moustache and a silver tray"> | **Herr Leopold** | Humor: head waiter at the fictional Café Morgenstern in Vienna, grumpy and impeccably polite. |
| <img src="04-anton-krail.png" width="140" alt="Gaunt detective in a winter coat, black and white"> | **Anton Krail** | Crime: a private detective in Vienna, 1927. You work with him on a death in a theater box. |
| <img src="05-frau-brandl.png" width="140" alt="Stern woman with a scarf on the phone"> | **Frau Brandl** | Conversation training for customer service: an angry customer whose heating has failed. `Feedback` reviews the conversation, `Neu` starts a different situation. |
| <img src="06-dr-irma-lenz.png" width="140" alt="Professor with grey curls and two pairs of glasses"> | **Dr. Irma Lenz** | Sparring partner: a retired professor of logic from Graz who tests your ideas, plans and opinions. |

## Files

Each card comes as two files:

- `NN-name.png`: avatar with the card data embedded (`chara` text chunk), for importing
- `NN-name.json`: the same card data without the image, for reading and editing

## Usage

1. Download the PNG file with "Download raw file" on its GitHub page. Do not save the preview image, as that can lose the card data.
2. Import the file in the characters section of Unsloth Studio.
3. Start the chat.

Other programs that read Character Card V2 from PNG files should work too. This has not been tested.

## Adding cards

Add `NN-name.png` and `NN-name.json` with the same card data, and add a row to both READMEs. If you change a JSON file, the PNG card has to be rebuilt as well.

## How the cards were made

The texts were created with Claude, and the avatars were generated with Qwen-Image-2.1 in Unsloth Studio. All people and companies are fictional. This is not an official Unsloth project.

## License

Texts and images are licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), see [LICENSE](LICENSE). You may share and adapt them with attribution ("schmidt-software"), but not for commercial purposes.

The reason for this restriction: the image model is covered by the [Qwen Research License](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE), which permits its use for non-commercial purposes only.
