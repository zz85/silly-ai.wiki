"music composed" used in the liberal sense, cause it's an generative AI workflow, using mostly free/local approach.

What I did...

Step 1. Ask grok what's mrdoob's musical preference

<img width="884" height="546" alt="SCR-20260219-tlsk" src="https://github.com/user-attachments/assets/0b6baba8-54b6-4570-bfed-78acb3b82ad5" />

Told Grok to make that concise, so it becomes "Experimental/IDM electronic — glitchy, abstract, cerebral, with strong retro-synth and demoscene/chiptune undercurrents.".
<img width="856" height="669" alt="SCR-20260219-todz" src="https://github.com/user-attachments/assets/9b7d4367-dffd-4753-813a-164cac899700" />

Step 2. Copy the release notes and asked my local LLM model to turn that into a song.
Release notes: https://github.com/mrdoob/three.js/releases/tag/r183
It doesn't need to be a strong model, I used llama 3.2 in LM studio, just to minimize memory footprint so my system doesn't crash during music generation.

<img width="947" height="850" alt="SCR-20260219-tosv" src="https://github.com/user-attachments/assets/6a46966c-4240-4750-8a75-63728290c3bf" />


Step 3. Install and load up ACE-Step UI.
[ACE-Step UI](https://github.com/fspecii/ace-step-ui) is a Suno/Spotify like interface to the [ACE-Step 1.5 Open source model](https://github.com/ace-step/ACE-Step) for generating music.

Follow the recommended instructions for installation, which through [Pinokio](https://pinokio.co/) - the "one-click localhost cloud".

Give some time to download and install dependencies and models. Running the server also takes time because the models probably takes up 40GB in memory (There's 48GB ram on a M4 Pro, still I had to kill most applications otherwise my system runs out of memory).

Step 4. Copy the lyrics and used the ACE-Step UI.

<img width="356" height="1085" alt="SCR-20260219-tscg" src="https://github.com/user-attachments/assets/5784c2d1-1de3-4483-b43e-dcb93a246ae5" />

Step 5. Generate and wait!

OS might become unresponsive for some moments. I keep an eye on memory and CPU usage.
<img width="964" height="205" alt="SCR-20260219-tpww" src="https://github.com/user-attachments/assets/ea0ada9a-aff7-40e8-8582-d71d1b4b812b" />
<img width="998" height="145" alt="SCR-20260219-tpxt" src="https://github.com/user-attachments/assets/045fd4c6-d8e6-401d-9c11-b39b4b2f6dfb" />

It doesn't take too long tho, the resulting music is generated in about a minute!

[three.js r183](https://github.com/user-attachments/files/25435378/three.js.r183.-.take.3.mp3)

 