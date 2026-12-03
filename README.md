# 1080p-to-4K upscaling on my RTX 5090

I ran five upscalers on the same three 1920 × 1080 inputs. ReCaVSR was my pick for fine detail. RTX VSR finished fastest on all three clips. The comparison files put the input and five exports in the same frame.

| Scene | Shared 1080p input | Synchronized comparison | Matched still | Lanczos3 4K output | Timing and verification |
| --- | --- | --- | --- | --- | --- |
| Cat in side light | [Input](inputs/cat-whiskers-motion-1080p.mp4) | [Comparison](comparisons/cat-whiskers-motion-five-way.mp4) | [Still](comparisons/cat-whiskers-motion-five-way.png) | [Lanczos3](comparisons/cat-whiskers-motion-lanczos-2160p.mp4) | [JSON](measurements/cat-whiskers-motion-five-way.json) |
| Border collie in snow | [Input](inputs/dog-crossing-snow-1080p.mp4) | [Comparison](comparisons/dog-crossing-snow-five-way.mp4) | [Still](comparisons/dog-crossing-snow-five-way.png) | [Lanczos3](comparisons/dog-crossing-snow-lanczos-2160p.mp4) | [JSON](measurements/dog-crossing-snow-five-way.json) |
| Moving tram | [Input](inputs/tram-wires-and-rails-1080p.mp4) | [Comparison](comparisons/tram-wires-and-rails-five-way.mp4) | [Still](comparisons/tram-wires-and-rails-five-way.png) | [Lanczos3](comparisons/tram-wires-and-rails-lanczos-2160p.mp4) | [JSON](measurements/tram-wires-and-rails-five-way.json) |

I generated the silent sources at 1024 × 576 with Wan 2.2 TI2V 5B and prepared the shared inputs with FFmpeg Lanczos. I verified all 15 individual exports at 3840 × 2160, 24 fps, 120 frames, and matching input timestamps. The comparison MP4s are viewing layouts. I rated the picture by eye because I had no native 4K reference. [Input manifest](measurements/input.json) · [Wan model card](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)

## What I ran

| Upscaler | Publisher and approach | Code and weights | Downloaded weight files |
| --- | --- | --- | ---: |
| RTX VSR Ultra | NVIDIA. Packaged video enhancement filter accessed through NVEncC 9.43, High Bitrate Ultra mode 19. | The NVIDIA filter is proprietary. NVEncC is an MIT-licensed wrapper. | Model size undisclosed |
| RelayVSR X2 | LightX2V trained the fixed 2× variant of the RelayVSR method by Xijun Wang and colleagues. A Wan model supplies reference frames and a smaller decoder processes the video. | Public inference code and weights, Apache-2.0 | 10.25 GB |
| ReCaVSR | Xijun Wang and colleagues at the University of Science and Technology of China. One-step streaming diffusion based on Wan2.2-TI2V-5B, with FlashDecoder in this run. | Public inference code and weights, Apache-2.0 | 10.84 GB |
| Kandinsky VSR 2.0 | Kandinsky Lab. Tiled latent diffusion using a 1.41B-parameter transformer, video VAE and 2×/4× latent upscaler bank. | Public inference code and weights, MIT. Some Diffusers templates retain Apache-2.0 notices. | 17.45 GB |
| Lanczos3 | Conventional windowed-sinc resampling. NVEncC 9.43 for the timed 4K export, with FFmpeg used earlier to prepare the shared 1080p inputs. | Open-source implementation | No weights |

I list checkpoint sizes in decimal GB. For RelayVSR X2 I used `wan_x2` and `flash_x2`. For ReCaVSR I used the transformer, prompt embedding and FlashDecoder. I used Kandinsky at 2×. Its bundle contains both scales.

[NVIDIA VSR documentation](https://docs.nvidia.com/maxine/vfx/latest/Filters/VideoSuperResolution.html) · [NVEncC](https://github.com/rigaya/NVEnc#nvenc-source-code) · [RelayVSR X2 weights](https://huggingface.co/lightx2v/RelayVSR_X2) · [Original RelayVSR](https://github.com/kopperx/RelayVSR) · [ReCaVSR code](https://github.com/kopperx/ReCaVSR) · [ReCaVSR weights](https://huggingface.co/kopper/ReCaVSR) · [Kandinsky code](https://github.com/kandinskylab/kandinsky-video-sr) · [Kandinsky weights](https://huggingface.co/kandinskylab/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers) · [FFmpeg’s Lanczos scaler](https://ffmpeg.org/ffmpeg-scaler.html)

## Reproduce one export

I ran this PowerShell command on Windows with [NVEncC 9.43](https://github.com/rigaya/NVEnc/releases/tag/9.43) and NVIDIA driver 621.40. Replace `input.mp4` with a downloaded input. Mode 19 is High Bitrate Ultra. NVEncC documents VFX SDK 1.2+ for mode 19 and `nvngx_vsr.dll` from SDK 1.3+ for the strength setting below. [Filter requirements](https://github.com/rigaya/NVEnc/blob/9.43/NVEncC_Options.en.md#--vpp-resize-stringparam1value1param2value2)

~~~text
.\NVEncC64.exe --avhw --codec h264 --preset p5 --cqp 16 --profile high --colormatrix auto --colorprim auto --transfer auto --colorrange auto --output-res 3840x2160 --vpp-resize algo=ngx-vsr,vsr-quality=19,vsr-strength=1 -i input.mp4 -o output-4k.mp4
~~~

I check the output with `ffprobe -v error -select_streams v:0 -count_frames -show_entries stream=width,height,avg_frame_rate,nb_read_frames -of json output-4k.mp4`. The expected values are 3840 × 2160, 24 fps and 120 frames. The JSON receipts also record the timestamp check.

I timed Lanczos3 with the same decode and encode settings. Replace the value after `--vpp-resize` with `algo=lanczos3` and use a new output filename. For CPU Lanczos, run `ffmpeg -i input.mp4 -vf scale=3840:2160:flags=lanczos -c:v libx264 -preset fast -crf 18 lanczos-4k.mp4`. The CPU version has its own encoder and timing.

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
| Lanczos3 | 9.24 s | 9.48 s | 9.21 s | Around or below RTX VSR |

I included startup for Lanczos3, RTX VSR and RelayVSR. I loaded ReCaVSR and Kandinsky once per batch in 71.0 and 51.6 seconds, respectively. I timed their renders and encodes after load. The receipts record input and output hashes.

| Lanczos3 export | End-to-end throughput | H.264 MP4 size | Timing verification |
| --- | ---: | ---: | --- |
| Cat | 12.98 frames/s | 15.88 MiB | 120/120 timestamps match |
| Dog in snow | 12.66 frames/s | 24.99 MiB | 120/120 timestamps match |
| Tram | 13.03 frames/s | 17.73 MiB | 120/120 timestamps match |

I calculated throughput as 120 frames divided by wall time. The exports play at 24 fps.

## Try it on your card

I only benchmarked the RTX 5090. If you run the same clip, I’d like to know which export you’d keep. Share your GPU, input clip, upscaler, settings, export time and whether the clock includes model load in [GitHub Issues](https://github.com/mkhomutskyi/rtx-5090-video-upscaling/issues). If the run fails, include the error.
