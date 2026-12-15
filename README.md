# Local Director

Your story -> beats -> Hindi dialogue -> MiniMax H3 clips in ComfyUI -> one finished film.

## Update from your current version
1. Close the app.
2. Copy your old `local-director` folder somewhere safe (backup).
3. Unzip the new files over the old folder. Keep your `data` folder - it holds your projects and settings.
4. Double-click `start.bat`. The first start installs one or two small packages (needs internet).

## Writer (Setup tab)
| Writer | What you need | Notes |
|---|---|---|
| Gemini | API key from Google AI Studio, model `gemini-4-hydrogen` | Recommended. Free tier has limits; Google may use free-tier text. Thinking: low = fastest. |
| Ollama | Ollama running, model `director` | Offline. Slower, especially the first call while the model loads. |
| NVIDIA / OpenAI | API key, URL, model | Reasoning is switched off for Nemotron so it answers directly. |

Press **Save**, then **Test writer**. Do this before planning a film.

The "Second pass" checkbox re-checks logic and Hindi. It is off by default because it roughly doubles writing time.

## Making a film
1. **Story tab**: add a photo for every character and place. For a childhood photo use the same name and choose age
   "child". Write your story, choose the length, press the break-into-beats button.
   ![Story tab](docs/Story-Building.webp)
2. **Storyboard tab**: scenes are written a few at a time. Open a scene and **click the characters and places** that
   should be in it (they are pre-selected by name and age). Keeping 2-4 per scene works best; 9 pictures is the limit.
   ![Storyboard tab](docs/storyboard.webp)
3. Check the dialogue, tick **Approved** (or Approve all).
4. Render **scenes 1 and 2 first** and watch them. Then **Render remaining** and **Join film**.

Only the selected pictures are sent to MiniMax. A scene marked "continue" also has the previous clip's last frame
pinned as its first frame, so render scenes in order. A change of age always starts a new shot.
Scenes with a child are kept age-appropriate and rendered without any LoRA. Body-shape LoRAs are never applied.

## ComfyUI
- Default URL http://127.0.0.1:8188. Start ComfyUI before rendering.
- Your pi-H3 workflow is built in. To use a changed one: Workflow -> Export (API), upload it in the MiniMax slot.
- The app writes its own MiniMax prompt, so the workflow's prompt upsampler is skipped.
- Setup lists the workflow's LoRAs. Untick any you don't want applied to every clip.

## Limits
- Voices can differ between clips (no voice reference is connected).
- Faces and clothes can drift over long "continue" chains; use a new shot every few scenes.

## If writing fails
The red message says which service failed and why. The last raw reply is saved in `data/last_reply.txt`.
- "rate limited / 429": the free limit is used up. Wait, or switch the Writer.
- "model is thinking" for several minutes: use thinking level low (Gemini) or a smaller / non-thinking model.

## Chained Qwen stills (v5)
Each still (from scene 2) uses the previous scene's selected still as picture 1, then the selected people, then places if a slot is free.
Map enough "Reference image" slots in Setup (3 for two people). Untick "Still follows the previous scene's still" when the place or time changes.
"Qwen stills" makes the missing ones in order. "Redo stills from this scene onward" remakes the rest after you change one.

## v6: Qwen 2.1 or P-H3 for the stills
- Setup -> "Image model for the stills": Qwen-Image 2.1 or P-H3 image. Upload your P-H3 API workflow in the "Image workflow (P-H3 image)" slot and check Picture 1 to 9.
- The writer writes each scene's image prompt for the chosen model (set it before writing the scripts). Prompts already written work with either model.
- P-H3 prompts follow MiniMax's edit guide: one paragraph that defines <Subject N> / <Picture N>, states the target image and how each subject is preserved, then the scene. When a still follows the previous one, the previous still is Picture 1.
- "Upload my own start image" in a scene: your picture becomes the still and the clip opens on it.
- Long films are planned in chunks.

## v7: Music tab
"3 · Music" reads your scenes and writes a score plan: cues (scene ranges with times), a MiniMax Music style prompt and a structure (lyrics box, tags only) for each, plus level and fades. Edit any cue; copy buttons for each box.

## v7c: Group photo reference
Cast -> Type "Group photo (several people)", then list the people left to right: Ishaan (man), Ria (woman), Kabir (man). A scene where all of them appear uses that one picture (stills and MiniMax video); scenes with only some of them use their separate photos.

## v7d: Ideogram image model
Setup -> "Image model for the stills" -> Ideogram (JSON prompt). The writer then writes every scene's image prompt as an
Ideogram 4.0 JSON object (high_level_description, style_description, compositional_deconstruction with background and
elements). The app checks and tidies it before sending (key order, upper-case hex colours, bbox 0-1000 with Y first, no
code fences, 9000-character cap) and puts it into the prompt box of your Ideogram workflow (Setup -> Image workflow
(Ideogram)). Ideogram has no reference photos: fill each character's Look in the cast. Optional: layout boxes (bbox),
Ideogram width / height. Use "Rewrite image prompts for Ideogram" on scripts written earlier.
Format source: https://docs.ideogram.ai/prompting/json-prompting

## v7e: Costume plan
Story tab -> Costumes. The writer decides each character's outfits (A, B, C) once; every scene then names an outfit letter
per person and the clothes are copied word for word from the list into the scene's Wardrobe, the still prompts (Qwen,
P-H3) and the MiniMax video prompt. Edit the list or pick another outfit per scene in the scene drawer.
For a film that is already planned: "Let the writer decide the costumes" / "Choose outfits for every scene", then
"Rewrite image prompts".
