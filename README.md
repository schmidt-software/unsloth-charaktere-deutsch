# Character cards for Unsloth Studio

**English** | [Deutsch](README.de.md)

Nine original German-language character cards in the Character Card V2 format, each with an avatar. The cards always reply in German.

## Characters

| Avatar | Name | What it is about |
| :--- | :--- | :--- |
| <img src="01-die-karlshuette.png" width="140" alt="Snow-covered mountain hut with one lit window"> | **Die Karlshütte** | Mystery with several characters: a snowed-in mountain hut in the Totes Gebirge range, October 1987. Resi the innkeeper, Siebert the geologist, Vroni the helper, the old man by the stove, and many small things that do not quite add up. |
| <img src="02-bereitschaft.png" width="140" alt="Red alarm bell in front of a server rack"> | **Bereitschaft** (On Call) | IT incident exercise at the fictional company Nordkessel GmbH. The game master simulates systems, monitoring and colleagues. Commands: `Tipp` (hint), `Stand` (timeline), `Ende` (debrief), `Neu` (new incident). |
| <img src="03-herr-leopold.png" width="140" alt="Head waiter with a moustache and a silver tray"> | **Herr Leopold** | Humor: head waiter at the fictional Café Morgenstern in Vienna, grumpy and impeccably polite. |
| <img src="04-anton-krail.png" width="140" alt="Gaunt detective in a winter coat, black and white"> | **Anton Krail** | Crime: a private detective in Vienna, 1927. You work with him on a death in a theater box. |
| <img src="05-frau-brandl.png" width="140" alt="Stern woman with a scarf on the phone"> | **Frau Brandl** | Conversation training for customer service: an angry customer whose heating has failed. `Feedback` reviews the conversation, `Neu` starts a different situation. |
| <img src="06-dr-irma-lenz.png" width="140" alt="Professor with grey curls and two pairs of glasses"> | **Dr. Irma Lenz** | Sparring partner: a retired professor of logic from Graz who tests your ideas, plans and opinions. |
| <img src="07-das-marktrecht.png" width="140" alt="Medieval miniature: judge between a baker and a miller"> | **Das Marktrecht** | Court game, 1348: you are the town judge in a fictional market town, hear witnesses and pass judgments that have consequences later. Commands: `Urteil` (verdict), `Federl` (ask the clerk about precedent), `Stand` (state of the town), `Nächster Fall` (next case). |
| <img src="08-das-gehaltsgespraech.png" width="140" alt="Department manager at a meeting table"> | **Das Gehaltsgespräch** (The Salary Talk) | Negotiation training with a fair department manager on a tight budget. `Feedback` reviews the talk, `Neu` switches to another manager, `Schwer` makes it harder. |
| <img src="09-kater-nepomuk.png" width="140" alt="Baroque portrait of a tabby cat with a ruff collar"> | **Kater Nepomuk** | Humor: a talking house cat who considers you his staff and rates your decisions in sardines. |

## Files

Each card is a single PNG file (`NN-name.png`): the avatar with the complete card data as Base64 JSON in the `chara` text chunk.

## Usage

1. Download the PNG file with "Download raw file" on its GitHub page. Do not save the preview image, as that can lose the card data.
2. Import the file in the characters section of Unsloth Studio.
3. Start the chat.

Other programs that read Character Card V2 from PNG files should work too. This has not been tested.

## Adding cards

Add the PNG card as `NN-name.png` and add a row to both READMEs.

## How the cards were made

The texts were created with Claude, and the avatars were generated with Qwen-Image-2.1 in Unsloth Studio. All people and companies are fictional. This is not an official Unsloth project.

## License

Texts and images are licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), see [LICENSE](LICENSE). You may share and adapt them with attribution ("schmidt-software"), but not for commercial purposes.

The reason for this restriction: the image model is covered by the [Qwen Research License](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE), which permits its use for non-commercial purposes only.
