# Four video upscalers on an RTX 5090

I compared four ways to turn the same 1080p footage into 4K on my RTX 5090. Download the five-second MP4s and pause the four-way playback on a whisker, a snowflake, or a window edge. The comparisons show the full picture and the same close-up in each tile.

| Scene | Shared 1080p input | Synchronized comparison | Matched still | Timing and verification |
| --- | --- | --- | --- | --- |
| Cat in side light | [Input](inputs/cat-whiskers-motion-1080p.mp4) | [Comparison](comparisons/cat-whiskers-motion-four-way.mp4) | [Still](comparisons/cat-whiskers-motion-four-way.png) | [JSON](measurements/cat-whiskers-motion-four-way.json) |
| Border collie in snow | [Input](inputs/dog-crossing-snow-1080p.mp4) | [Comparison](comparisons/dog-crossing-snow-four-way.mp4) | [Still](comparisons/dog-crossing-snow-four-way.png) | [JSON](measurements/dog-crossing-snow-four-way.json) |
| Moving tram | [Input](inputs/tram-wires-and-rails-1080p.mp4) | [Comparison](comparisons/tram-wires-and-rails-four-way.mp4) | [Still](comparisons/tram-wires-and-rails-four-way.png) | [JSON](measurements/tram-wires-and-rails-four-way.json) |

The comparison files are 24 fps viewing layouts made from the separate 4K exports. Wan 2.2 TI2V 5B generated the silent source clips at 1024 × 576. I took 120 frames from each, prepared the 1080p inputs with Lanczos, and gave each method the same input bytes. I verified full decoding and matching frame timestamps for all 12 exports. The generated sources have no original 4K capture. [Wan model card](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) · [Input manifest](measurements/input.json)

## What I ran

| Upscaler | Publisher and approach | Code and weights | Downloaded weight files |
| --- | --- | --- | ---: |
| RTX VSR Ultra | NVIDIA. Packaged video enhancement filter accessed through NVEncC 9.43, High Bitrate Ultra mode 19. | The NVIDIA filter is proprietary. NVEncC is an MIT-licensed wrapper. | Model size undisclosed |
| RelayVSR X2 | LightX2V trained the fixed 2× variant of the RelayVSR method by Xijun Wang and colleagues. A Wan model supplies reference frames and a smaller decoder processes the video. | Public inference code and weights, Apache-2.0 | 10.25 GB |
| ReCaVSR | Xijun Wang and colleagues at the University of Science and Technology of China. One-step streaming diffusion based on Wan2.2-TI2V-5B, with FlashDecoder in this run. | Public inference code and weights, Apache-2.0 | 10.84 GB |
| Kandinsky VSR 2.0 | Kandinsky Lab. Tiled latent diffusion using a 1.41B-parameter transformer, video VAE and 2×/4× latent upscaler bank. | Public inference code and weights, MIT. Some Diffusers templates retain Apache-2.0 notices. | 17.45 GB |
| Lanczos | Conventional windowed-sinc resampling as implemented in FFmpeg. | Open-source implementation | No weights |

GB means one billion bytes. The sizes are the local Safetensors files. RelayVSR X2 used `wan_x2` and `flash_x2`. ReCaVSR used the transformer, prompt embedding and FlashDecoder files. Kandinsky's figure is for the entire tested Diffusers bundle, including both scales. This run used 2×. Disk size and GPU memory measure different things.

[NVIDIA VSR documentation](https://docs.nvidia.com/maxine/vfx/latest/Filters/VideoSuperResolution.html) · [NVEncC](https://github.com/rigaya/NVEnc#nvenc-source-code) · [RelayVSR X2 weights](https://huggingface.co/lightx2v/RelayVSR_X2) · [Original RelayVSR](https://github.com/kopperx/RelayVSR) · [ReCaVSR code](https://github.com/kopperx/ReCaVSR) · [ReCaVSR weights](https://huggingface.co/kopper/ReCaVSR) · [Kandinsky code](https://github.com/kandinskylab/kandinsky-video-sr) · [Kandinsky weights](https://huggingface.co/kandinskylab/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers) · [FFmpeg’s Lanczos scaler](https://ffmpeg.org/ffmpeg-scaler.html)

## Reproduce one export

On Windows with a supported NVIDIA RTX GPU and driver, download [NVEncC 9.43](https://github.com/rigaya/NVEnc/releases/tag/9.43) and any one of the 1080p inputs above. Run this PowerShell command from the folder containing the executable. If the executable is on your PATH, use `NVEncC64.exe`. Pass the path to the downloaded clip after `-i`. Mode 19 is High Bitrate Ultra. [NVIDIA’s mode table](https://docs.nvidia.com/maxine/vfx/latest/Filters/VideoSuperResolution.html)

~~~text
.\NVEncC64.exe --avhw --codec h264 --preset p5 --cqp 16 --profile high --colormatrix auto --colorprim auto --transfer auto --colorrange auto --output-res 3840x2160 --vpp-resize algo=ngx-vsr,vsr-quality=19,vsr-strength=1 -i input.mp4 -o output-4k.mp4
~~~

Check the output with `ffprobe -v error -select_streams v:0 -count_frames -show_entries stream=width,height,r_frame_rate,nb_read_frames -of json output-4k.mp4`. For these inputs I expect 3840 × 2160, 24 fps and 120 frames. The receipts report a separate comparison of the frame timestamps.

For ReCaVSR, follow the publisher’s Linux setup. With the project and checkpoints in place, this adapts the publisher’s command to a full 1080p input at 2×. The release CLI exports silent video. My timed run used a separate batch runner that reused the loaded checkpoint across shots. [ReCaVSR quick start](https://github.com/kopperx/ReCaVSR#quick-start)

~~~sh
uv run python inference.py --input input.mp4 --output recavsr-4k.mp4 --scale 2 --decoder flashdecoder --no-compile-blocks --no-compile-decoder
~~~

The other runs used the original `lightx2v/RelayVSR_X2` checkpoint in BF16 with block offload, SDPA, 24-frame chunks and four-frame overlaps. ReCaVSR used the original `kopper/ReCaVSR` checkpoint in BF16 with FlashDecoder. Kandinsky used the original `kandinskylab/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers` checkpoint with the native tiled pipeline. Start with the publishers’ installation instructions for those models. [RelayVSR X2](https://huggingface.co/lightx2v/RelayVSR_X2) · [ReCaVSR](https://github.com/kopperx/ReCaVSR) · [Kandinsky Video SR](https://github.com/kandinskylab/kandinsky-video-sr)

## Measured waits

| Upscaler | Cat | Dog in snow | Tram | My picture-quality rank |
| --- | ---: | ---: | ---: | --- |
| Kandinsky VSR 2.0 | 1345.08 s | 898.00 s | 1520.63 s | 1st · Best picture |
| ReCaVSR | 65.13 s | 41.23 s | 41.14 s | 2nd · Close to Kandinsky |
| RelayVSR X2 | 140.64 s | 128.61 s | 122.40 s | 3rd |
| RTX VSR Ultra | 4.92 s | 4.46 s | 4.39 s | 4th |
| Lanczos | — | — | — | Around or below RTX VSR |

RTX VSR and RelayVSR include per-clip startup. ReCaVSR and Kandinsky loaded once per batch in 71.0 and 51.6 seconds, respectively. Their per-clip clocks cover rendering and encoding after load. Lanczos was used in the shared 1080p preparation. There is no Lanczos-only 4K time for these clips. The ranks are my visual judgment. ReCaVSR is my practical choice for finishing in 4K. Source, comparison, and individual export hashes are in the JSON receipts. Individual 4K hashes document the verification of the local exports.

Before these runs, the ComfyUI prompt log reported 139.33 s to generate the original cat clip with Wan, 118.31 s for the dog and 116.37 s for the tram. Those are source-generation times.
