# HumanScope

[Русский](README.md) · **English**

HumanScope is a ChatGPT and Codex plugin for writing and editing prose in Russian and English. Before editing, it reads the findings of the StoryScope study, considers the genre, and checks what each paragraph adds for the reader.

[StoryScope research paper](https://arxiv.org/abs/2604.03136) · [HumanScope instructions](skills/humanscope/SKILL.en.md)

## Example

> Edit this email to my professor. Keep my tone and make the request clearer.

**Original**

“I’m writing about the possibility of an extension. I wanted to ask whether it would be possible to submit the assignment on Monday.”

**Suggested edit**

“Could I submit the assignment on Monday?”

A short story calls for a different judgment. If a character silently clears a second cup from the table, a sentence explaining how lonely they feel may add little. Whether to cut that sentence depends on the scene.

## Installation

**ChatGPT.** If your workspace supports plugin uploads, download the [HumanScope plugin ZIP](https://github.com/Sw1ziy/HumanScope/releases/download/v1.0.2/HumanScope-1.0.2.zip) and upload it through the plugin directory. Install HumanScope and select **Try in chat**.

**Codex.** Copy the entire [humanscope folder](skills/humanscope) into your user skills directory. For example, ask “Use `$humanscope` to edit this email.”

## Credits

Рома Ляхно / Roman Liakhno — HumanScope
