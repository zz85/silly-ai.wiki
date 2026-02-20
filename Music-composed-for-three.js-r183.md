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

It doesn't take too long tho, the resulting music is generated in about a minute...

## Enjoy! Here's the [three.js r183 Music](https://github.com/user-attachments/files/25435378/three.js.r183.-.take.3.mp3)

 
<img width="1121" height="317" alt="SCR-20260219-tstg" src="https://github.com/user-attachments/assets/191ffc2c-45d6-42a8-9e7c-5fcdc65ee913" />

<img width="362" height="1183" alt="SCR-20260219-tsry" src="https://github.com/user-attachments/assets/b08b7b5a-52ab-4cf5-b420-f924f81a72fb" />

Step 6: Post-process video

I tried uploading the mp3 to X.com but it seems like they don't support audio only attachments, so I thought I could download the the original stretch it to fill the 4 minutes audio.

https://github.com/user-attachments/assets/e9b5ed14-fefe-4347-a3af-2fb7a87d2ab5

Then I used `rife-ncnn-vulkan` a RIFE (Real-Time Intermediate Flow Estimation) Deep-learning model implementation for the MAC for smooth interpolation.


https://github.com/user-attachments/assets/a684e32d-7195-4b05-8f5e-0e982af6b57d

then processed with motion blur in ffmpeg.


https://github.com/user-attachments/assets/5f4fd67d-293b-46ab-a9b3-9161defd4d69





Appendix: here's the lyrics generated

> Style: Experimental/IDM electronic — glitchy, abstract, cerebral, with strong retro-synth and demoscene/chiptune undercurrents.

> [Intro]
> (Synthetic, pulsing sounds)
> In the depths of code, where shadows play
> A new version emerges, to light the way
> Three.js r183, a milestone achieved
> A step forward for 3D, our dreams conceived

> [Verse 1]
> (Glitchy, distorted synths)
> Deprecated code, removed with care
> ESLint-plugin-import, no longer there
> Bump lodash, a new version in sight
> Global updates, day and night
> Animation, a world to explore
> BezierInterpolant, the path we adore
> Fixed typos, a minor repair
> AnimationAction, a step to share

> [Chorus]
> (Soaring, atmospheric pads)
> Three.js r183, a release so fine
> A new era dawns, for 3D design
> Glitchy, abstract, cerebral beats
> R183, the future meets

> [Verse 2]
> (Futuristic, ambient textures)
> AnimationMixer, DEVTOOLS in sight
> BatchedMesh, nextIndexStart, shining bright
> Enable per-instance opacity, a new way to see
> Add support for wireframe materials, a step to be free
> BindGroup, cache, and render too
> Camera, Clock, and Core, all updated anew
> GLSLNodeBuilder, Fix CubeDepthTexture, a minor fix
> Matrix4, Cache determinant result, a clever mix

> [Chorus]
> (Soaring, atmospheric pads)
> Three.js r183, a release so fine
> A new era dawns, for 3D design
> Glitchy, abstract, cerebral beats
> R183, the future meets

> [Bridge]
> (Distorted, industrial sounds)
> NodeBuilder, NodeMaterial, and more
> Cache camera* uniform nodes, a secret score
> UniformGroups, Partially updates, a subtle change
> ViewportDepthNode, Support reversed depth in range

> [Verse 3]
> (Futuristic, ambient textures)
> WebGLRenderer, fixes for reversed depth buffer
> WebGPURenderer, GodraysNode, a new feature to deliver
> Examples, updated and refined, a showcase so bright
> JoltPhysics, Puppeteer, and Utils, all in sight
> ESLint, migrate to flat config, a step to be wise
> Changelog generator, a tool to realize

> [Chorus]
> (Soaring, atmospheric pads)
> Three.js r183, a release so fine
> A new era dawns, for 3D design
> Glitchy, abstract, cerebral beats
> R183, the future meets

> [Outro]
> (Synthetic, pulsing sounds)
> In the depths of code, where shadows play
> Three.js r183, a milestone achieved today
> A step forward for 3D, our dreams conceived
> The future is bright, with Three.js, we proceed.
