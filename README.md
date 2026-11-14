## 5fish/SVT-AV1

**5fish/SVT-AV1** is a SVT-AV1 based encoder developed for both high fidelity and high efficiency AV1 encoding, and incorporates various tweaks, improvements, and features, alongside a set of easy-to-use parameters tailored specifically for 2D content such as anime and games.  

This fork includes developments from other SVT-AV1 versions - see [Acknowledgements](#Acknowledgements) for more info.  

### Guide – Filtering

Noise handling is always a complicated topic when it comes to encoding, especially with SVT-AV1.  
Here is the best practice we've found:  

For sources with heavy artistic noise, it's typically recommended to send the video straight to the encoder without denoising.  
Denoise will not help encoder achieve better compression, and will only result in worse encodes.  
Recommended encoder parameters for handling noisy sources is available in the next section.  

For sources that's intended to be clean and has only dithering or authoring noise, it's typically recommended to perform noise stabilisation or a protective denoise.  
The design goal of 5fish/SVT-AV1 is that it will try to preserve everything it receives and not smooth them out, and the goal here is to offload all the dynamic noise to the FGS layer, while feeding the encoder completely static image.  

We typically recommend a MVTools based noise stabilisation like this:  

```py
from vsdeband import pfdeband, placebo_deband
from vsdenoise import Prefilter, prefilter_to_full_range, mc_degrain, MVToolsPreset
from vstools import DitherType, finalize_clip
debanded = pfdeband(source, debander=placebo_deband, thr=2.0)
stabilized = mc_degrain(debanded, mfilter=source, prefilter=Prefilter.DFTTEST(prefilter_to_full_range(source, slope=4.0)), preset=MVToolsPreset.HQ_COHERENCE, thsad=40, tr=4)
final = finalize_clip(stabilized, dither_type=DitherType.NONE)
```

For some sources a WNNM or NCSR based denoise can be good.  
When using a denoise, sometimes applying a <u>static</u> regrain can also be good to encourage the encoder to retain weak information.  

```py
from vsdeband import Grainer, pfdeband, placebo_deband
from vsdenoise import Prefilter, prefilter_to_full_range, mc_degrain, wnnm
debanded = pfdeband(source, debander=placebo_deband, thr=2.0)
ref = mc_degrain(source, prefilter=Prefilter.DFTTEST(prefilter_to_full_range(source, slope=4.0)), thsad=140, tr=2)
denoised = wnnm(debanded, ref=ref, sigma=1.00, tr=1, block_step=5)
regrained = Grainer.SIMPLEX(denoised, strength=[1.5, 0.5], size=3.0, static=True, luma_scaling=0.0)
final = finalize_clip(regrained, dither_type=DitherType.NONE)
```

We also recommend using NL4D from [ChillFish8/av-denoise](https://github.com/ChillFish8/av-denoise) with a much more conservative `_scale` value than default. This is a denoiser specifically developed for SVT-AV1, and is especially good at achieving a mini filesize on very noisy source.  

### Guide – Encoding Parameters

We've incorporated all 5fish/SVT-AV1 features for 2D content into 4 simple parameters below.  
We recommend you to start with these 4 parameters.  

Please note that you should always start with these parameters on their own. You shouldn't take any parameters from other SVT-AV1 variants, including parameters like `--tune`. Many newer features in 5fish/SVT-AV1 replaces and conflicts with older features typically used in other variants.  

* `--preset` adjusts the speed of the encoder. The lower the number, the slower the encode will be.  
  * For good encode quality with a reasonable encode time, we recommend `--preset 1`.  
  * If you want a faster encode, you can use numerically higher presets, but we recommend you to use at most `--preset 4`.  

* `--crf` is the starting point of rate control and adjusts the quality and filesize of the encode. The lower the number, the higher the quality will be, and the bigger the output filesize will be.  
  * People aiming at high fidelity encode should be looking at `--crf 18.00` or lower.  
  * Starting from `--crf 24.00` level, the quality degradation starts to become visible. At this level, the encode wouldn't be too large, while the details are still mostly retained.  
  * For people aiming at tiny filesize, you can start at `--crf 30.00`.  
  * You can make a test encode, have a look at the quality and the filesize you get, and decide what `--crf` suits your situation.  
  * Optionally, if you're handling sources that include annoying flashbacks, `--mbr` can also be used to limit the bitrate in those sections.  

* `--lineart-psy-bias` controls how aggressive the encoder will retain lineart, and `--texture-psy-bias` controls how aggressive the encoder will retain texture and noise.  
  * `--lineart-psy-bias 3 --texture-psy-bias 3` is the default value and should give a balanced experience.  
  * If you see your source has a lot of weak lineart, chroma only lineart, or similar features, you can try increasing `--lineart-psy-bias` to values like `5` or higher.  
  * If your source is heavy on texture, you can try increasing `--texture-psy-bias` to values such as `5`.  
  * Both `--texture-psy-bias 6` and `7` are tuned to handle extremely noisy sources. However, `6` and `7` have very different strategies and might be suitable for different types of noise.  
  * You should make test encodes, see how each value performs, and then decide on the values to use for your source.  

Here is an example command for a decent mini encode, using these 4 parameters and FFmpeg for input:  
```sh
ffmpeg -i SOURCE.mkv -strict -1 -f yuv4mpegpipe -pix_fmt yuv420p10le - | SvtAv1EncApp -b OUTPUT.webm -i - --preset 1 --crf 26.00 --lineart-psy-bias 3 --texture-psy-bias 3 --color-primaries 1 --transfer-characteristics 1 --matrix-coefficients 1
```

For advanced users, you can check [Parameters.md](Docs/Parameters.md#guide--further-tuning-the-encoder) for all available parameters and explanations on what they do. Checking Parameters.md is highly suggested over using `--help`, as detailed explanations are only available in Parameters.md.  

### Build

For standalone encoder, you can download our optimised builds for Windows, Linux, and macOS from [GitHub Releases](../../releases).  
To build it yourself, for performance, always use clang over gcc or msvc, and then run `Build/linux/build.sh --native --static --release --enable-lto --enable-pgo` to build a decent binary. For the best performance, check how we do it in the [GitHub Action](https://github.com/Akatmks/build-svt-av1).  

HandBrake builds are also available [here](https://github.com/Uranite/HandBrake-5fish-SVT-AV1#handbrake-5fish-svt-av1) thanks to Yiss.  

### Contributions

You're welcome to report any encoding issues to us. Bugs and crashes aside, if you have a source where you think the encoder is performing poorly, we're happy to have a look at it and see if we can improve the encoding quality in any way.  

For pull requests, if your feature can be contained in a toggleable commandline parameter, we'll be able to accept it much easier. If you believe your feature will benefit a wide range of sources, we'll happily make it enabled by default.  

Please note that we only judge a feature based on visual quality and never metric performance.  

### Acknowledgements

This fork and its feature set stands on the work of various entities and individuals, and would not be possible without their contributions, whether direct or indirect.

A huge thank you goes out to [Akatsumekusa](https://github.com/Akatmks), the main driving force behind new developments and continued maintenance on this fork.

In addition, thank you to the mainline team for their work on [SVT-AV1](https://gitlab.com/AOMediaCodec/SVT-AV1), the psy-ex team for their work on [SVT-AV1-PSY](https://github.com/psy-ex/svt-av1-psy) and its successors [-HDR](https://github.com/juliobbv-p/svt-av1-hdr) maintained by juliobbv and [-PSYEX](https://github.com/BlueSwordM/svt-av1-psyex) maintained by BlueSwordM, Trix for their work on [-Essential](https://github.com/nekotrix/SVT-AV1-Essential), Yiss for the developments in [-Tritium](https://github.com/Uranite/svt-av1-tritium), Clybius for their features in [SVT-AV1-HDR-Personalized](https://github.com/Clybius/svt-av1-hdr-personalized), and various other people contributing features into -Tritium and -HDR.  
5fish/ v4.3 is downstream of -Tritium, a SVT-AV1 variant based on -HDR which takes in features from all over the community. With -Tritium as a base, 5fish/ v4.3 incorporates its own native features.  

Lastly, thank you to the many members within the AV1 encoding communities for contributing in various aspects, whether it be in the form of new & improved code, issue reports, test results, knowledge, or ideas.

### License

Up to v0.8.7, SVT-AV1 is licensed under the BSD-2-clause license and the Alliance for Open Media Patent License 1.0.  
See [LICENSE](LICENSE-BSD2.md) and [PATENTS](PATENTS.md) for details.  
Starting from v0.9, SVT-AV1 is licensed under the BSD-3-clause clear license and the Alliance for Open Media Patent License 1.0.  
See [LICENSE](LICENSE.md) and [PATENTS](PATENTS.md) for details.

In v4.3, 5fish/SVT-AV1 adapts `--mc-denoise` feature from SVT-AV1-Tritium v4.3.1. This feature includes GPL-licensed code, and therefore 5fish/SVT-AV1 v4.3 binaries shipped in the [GitHub Releases](../../releases) are licensed under GNU General Public License v3.0 or later, and the Alliance for Open Media Patent License 1.0.  
See [LICENSE](LICENSE-GPLv3.txt) and [PATENTS](PATENTS.md) for details.  

You can build 5fish/SVT-AV1 with `-DENABLE_GPL_MVUTENSILS=OFF` to remain under BSD-3-clause clear license and the Alliance for Open Media Patent License 1.0.  
