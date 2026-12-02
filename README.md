# Four video upscalers on an RTX 5090

I compared four ways to turn the same 1080p footage into 4K on my RTX 5090. Download the five-second MP4s and pause the four-way playback on a whisker, a snowflake, or a window edge. The comparisons show the full picture and the same close-up in each tile.

| Scene | Shared 1080p input | Synchronized comparison | Matched still | Timing and verification |
| --- | --- | --- | --- | --- |
| Cat in side light | [Input](inputs/cat-whiskers-motion-1080p.mp4) | [Comparison](comparisons/cat-whiskers-motion-four-way.mp4) | [Still](comparisons/cat-whiskers-motion-four-way.png) | [JSON](measurements/cat-whiskers-motion-four-way.json) |
| Border collie in snow | [Input](inputs/dog-crossing-snow-1080p.mp4) | [Comparison](comparisons/dog-crossing-snow-four-way.mp4) | [Still](comparisons/dog-crossing-snow-four-way.png) | [JSON](measurements/dog-crossing-snow-four-way.json) |
| Moving tram | [Input](inputs/tram-wires-and-rails-1080p.mp4) | [Comparison](comparisons/tram-wires-and-rails-four-way.mp4) | [Still](comparisons/tram-wires-and-rails-four-way.png) | [JSON](measurements/tram-wires-and-rails-four-way.json) |

The comparison files are 24 fps viewing layouts made from the separate 4K exports. Wan 2.2 TI2V 5B generated the silent source clips at 1024 × 576. I took 120 frames from each, prepared the 1080p inputs with Lanczos, and gave each method the same input bytes. I verified full decoding and matching frame timestamps for all 12 exports. The generated sources have no original 4K capture. [Wan model card](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) · [Input manifest](measurements/input.json)

## Reproduce one export

On Windows with a supported NVIDIA RTX GPU and driver, download [NVEncC 9.43](https://github.com/rigaya/NVEnc/releases/tag/9.43) and any one of the 1080p inputs above. Run this PowerShell command from the folder containing the executable. If the executable is on your path, omit the leading `.`. Pass the path to the downloaded clip after `-i`. Mode 19 is High Bitrate Ultra. [NVIDIA’s mode table](https://docs.nvidia.com/maxine/vfx/latest/Filters/VideoSuperResolution.html)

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

| Scene | RTX VSR | RelayVSR | ReCaVSR | Kandinsky |
| --- | ---: | ---: | ---: | ---: |
| Cat | 4.92 s | 140.64 s | 65.13 s | 1345.08 s |
| Dog | 4.46 s | 128.61 s | 41.23 s | 898.00 s |
| Tram | 4.39 s | 122.40 s | 41.14 s | 1520.63 s |

RTX VSR and RelayVSR include per-clip startup. ReCaVSR and Kandinsky loaded once per batch in 71.0 and 51.6 seconds, respectively. Their per-clip clocks cover rendering and encoding after load. These are the recorded runs on one machine. Source, comparison, and individual export hashes are in the JSON receipts. Individual 4K hashes document the verification of the local exports.
