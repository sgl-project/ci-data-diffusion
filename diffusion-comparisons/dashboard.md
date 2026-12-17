# SGLang-Diffusion Nightly Performance Dashboard

*Generated: Dec 17 | Commit: `0353a66`*

*Methodology `client-e2e-v1`: client-side latency through each framework's public API, from submit until the output is downloaded; 1 identical client warmup request(s) per case, discarded. First request = the first request after the server reports ready. Server perf dumps are telemetry only.*

*Excluded 23 historical run(s) from baselines and trends because their benchmark ref, measurement methodology or warmup count differs. Missing metadata is not treated as matching explicit metadata.*

## SGLang-Diffusion Performance

| Model | Risk | Client samples | Server samples | First request (s) | sglang median (s) |
|-------|------|----------------|----------------|-------------------|---------|
| Anima-Base-v1.0-Diffusers | ❌ | N/A | N/A | N/A | N/A |
| flux-3-image-klein-base | ❌ | N/A | N/A | N/A | N/A |
| flux-3-image-klein | ❌ | N/A | N/A | N/A | N/A |
| Qwen-Image-2512 | ❌ | N/A | N/A | N/A | N/A |
| Qwen-Image-Edit-2511 | ❌ | N/A | N/A | N/A | N/A |
| Z-Image-Turbo | ❌ | N/A | N/A | N/A | N/A |
| Wan2.2-T2V-A14B-Diffusers | ❌ | N/A | N/A | N/A | N/A |
| Wan2.2-TI2V-5B-Diffusers | ❌ | N/A | N/A | N/A | N/A |
| LTX-2.3 | ❌ | N/A | N/A | N/A | N/A |
| ideogram-4-fp8 | ❌ | N/A | N/A | N/A | N/A |
| Cosmos3-Super | ❌ | N/A | N/A | N/A | N/A |
| Wan2.2-I2V-A14B-Diffusers | ❌ | N/A | N/A | N/A | N/A |
| MiniMax-H3 | ❌ | N/A | N/A | N/A | N/A |

### Latency Trend: anima_base_t2i_1024

![Latency Trend anima_base_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_anima_base_t2i_1024.png)


### Latency Trend: flux3_base_t2i_1024

![Latency Trend flux3_base_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_flux3_base_t2i_1024.png)


### Latency Trend: flux3_distilled_t2i_1024

![Latency Trend flux3_distilled_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_flux3_distilled_t2i_1024.png)


### Latency Trend: qwen_image_2512_t2i_1024

![Latency Trend qwen_image_2512_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_qwen_image_2512_t2i_1024.png)


### Latency Trend: qwen_image_edit_2511

![Latency Trend qwen_image_edit_2511](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_qwen_image_edit_2511.png)


### Latency Trend: zimage_turbo_t2i_1024

![Latency Trend zimage_turbo_t2i_1024](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_zimage_turbo_t2i_1024.png)


### Latency Trend: wan22_t2v_a14b_720p

![Latency Trend wan22_t2v_a14b_720p](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_wan22_t2v_a14b_720p.png)


### Latency Trend: wan22_ti2v_5b_720p

![Latency Trend wan22_ti2v_5b_720p](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_wan22_ti2v_5b_720p.png)


### Latency Trend: ltx2.3_twostage_ti2v_2gpus

![Latency Trend ltx2.3_twostage_ti2v_2gpus](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_ltx2.3_twostage_ti2v_2gpus.png)


### Latency Trend: ideogram4_fp8_t2i_2gpu

![Latency Trend ideogram4_fp8_t2i_2gpu](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_ideogram4_fp8_t2i_2gpu.png)


### Latency Trend: cosmos3_super_t2v_2gpu

![Latency Trend cosmos3_super_t2v_2gpu](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_cosmos3_super_t2v_2gpu.png)


### Latency Trend: wan22_i2v_a14b_720p

![Latency Trend wan22_i2v_a14b_720p](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_wan22_i2v_a14b_720p.png)


### Latency Trend: minimax_h3_t2va_5s

![Latency Trend minimax_h3_t2va_5s](https://raw.githubusercontent.com/sgl-project/ci-data-diffusion/main/diffusion-comparisons/charts/latency_minimax_h3_t2va_5s.png)


## SGLang Performance Trend (Last 7 Runs)

| Date | Commit | anima_base_t2i_1024 (s) | flux3_base_t2i_1024 (s) | flux3_distilled_t2i_1024 (s) | qwen_image_2512_t2i_1024 (s) | qwen_image_edit_2511 (s) | zimage_turbo_t2i_1024 (s) | wan22_t2v_a14b_720p (s) | wan22_ti2v_5b_720p (s) | ltx2.3_twostage_ti2v_2gpus (s) | ideogram4_fp8_t2i_2gpu (s) | cosmos3_super_t2v_2gpu (s) | wan22_i2v_a14b_720p (s) | minimax_h3_t2va_5s (s) | Trend |
|------|--------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|-------|
| Dec 17 | `0353a66` | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |             |
| Dec 15 | `5cd87a1` | 2.36 | 6.71 | 1.18 | 7.45 | 13.88 | 0.52 | 198.49 | 50.03 | 9.43 | 3.67 | 117.99 | 195.19 | 71.71 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :arrow_down: |
| Dec 13 | `ab05fea` | 2.37 | 6.74 | 1.20 | 7.47 | 13.96 | 0.53 | 783.54 | 50.67 | 10.16 | 3.70 | 119.36 | 767.21 | 436.56 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :arrow_up: |
| Dec 11 | `a9e4548` | 2.38 | 6.75 | 1.19 | 7.49 | 13.96 | 0.52 | 198.91 | 50.62 | 9.60 | 3.70 | 118.97 | 195.11 | 71.68 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 09 | `f0707d2` | 2.36 | 6.77 | 1.19 | 7.50 | 13.94 | 0.52 | 199.76 | 50.62 | 9.02 | 3.74 | 118.31 | 193.25 | 71.96 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 07 | `bdb329b` | 2.35 | 6.79 | 1.20 | 7.65 | 13.92 | 0.53 | 199.25 | 50.64 | 9.32 | 3.73 | 118.01 | 193.19 | 71.89 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 05 | `4d2b0ae` | 2.35 | 6.77 | 1.20 | 7.67 | 13.93 | 0.53 | 199.64 | 50.63 | 9.43 | 3.74 | 118.27 | 193.09 | 71.98 | -- |

> [!CAUTION]
> **Action Required — Performance Alert**
>
> The following cases need attention:
> - anima_base_t2i_1024: SGLang latency is N/A (broken)
> - flux3_base_t2i_1024: SGLang latency is N/A (broken)
> - flux3_distilled_t2i_1024: SGLang latency is N/A (broken)
> - qwen_image_2512_t2i_1024: SGLang latency is N/A (broken)
> - qwen_image_edit_2511: SGLang latency is N/A (broken)
> - zimage_turbo_t2i_1024: SGLang latency is N/A (broken)
> - wan22_t2v_a14b_720p: SGLang latency is N/A (broken)
> - wan22_ti2v_5b_720p: SGLang latency is N/A (broken)
> - ltx2.3_twostage_ti2v_2gpus: SGLang latency is N/A (broken)
> - ideogram4_fp8_t2i_2gpu: SGLang latency is N/A (broken)
> - cosmos3_super_t2v_2gpu: SGLang latency is N/A (broken)
> - wan22_i2v_a14b_720p: SGLang latency is N/A (broken)
> - minimax_h3_t2va_5s: SGLang latency is N/A (broken)


---
*Generated by `generate_diffusion_dashboard.py` in SGLang nightly CI.*
