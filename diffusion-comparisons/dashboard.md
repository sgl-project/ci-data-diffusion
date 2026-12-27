# SGLang-Diffusion Nightly Performance Dashboard

*Generated: Dec 27 | Commit: `72f7dd1`*

*Methodology `client-e2e-v1`: client-side latency through each framework's public API, from submit until the output is downloaded; 1 identical client warmup request(s) per case, discarded. First request = the first request after the server reports ready. Server perf dumps are telemetry only.*

*Excluded 18 historical run(s) from baselines and trends because their benchmark ref, measurement methodology or warmup count differs. Missing metadata is not treated as matching explicit metadata.*

> [!WARNING]
> **Performance Regression Detected**
>
> - **wan22_t2v_a14b_720p** (sglang): 783.37s vs 4-run median 200.42s (+290.9%)
> - **wan22_i2v_a14b_720p** (sglang): 766.77s vs 4-run median 196.81s (+289.6%)
> - **minimax_h3_t2va_5s** (sglang): 435.99s vs 4-run median 71.91s (+506.3%)


## SGLang-Diffusion Performance

| Model | Risk | Client samples | Server samples | First request (s) | sglang median (s) |
|-------|------|----------------|----------------|-------------------|---------|
| Anima-Base-v1.0-Diffusers | ✅ | 3 | 3/3 | 2.67 | **2.37** |
| flux-3-image-klein-base | ✅ | 3 | 3/3 | 6.79 | **6.73** |
| flux-3-image-klein | ✅ | 3 | 3/3 | 1.26 | **1.20** |
| Qwen-Image-2512 | ✅ | 3 | 3/3 | 7.58 | **7.48** |
| Qwen-Image-Edit-2511 | ✅ | 3 | 3/3 | 14.03 | **13.97** |
| Z-Image-Turbo | ✅ | 3 | 3/3 | 0.65 | **0.51** |
| Wan2.2-T2V-A14B-Diffusers | ⚠️ | 3 | 3/3 | 752.75 | **783.37** |
| Wan2.2-TI2V-5B-Diffusers | ✅ | 3 | 3/3 | 50.54 | **50.60** |
| LTX-2.3 | ✅ | 3 | 3/3 | 10.24 | **9.01** |
| ideogram-4-fp8 | ✅ | 3 | 3/3 | 3.71 | **3.61** |
| Cosmos3-Super | ✅ | 3 | 3/3 | 119.76 | **119.34** |
| Wan2.2-I2V-A14B-Diffusers | ⚠️ | 3 | 3/3 | 746.64 | **766.77** |
| MiniMax-H3 | ⚠️ | 3 | 3/3 | 411.30 | **435.99** |

## SGLang Server-Side Breakdown

| Model | Server total (s) | Text encode (s) | Denoise (s) | Decode (s) | Median denoise step (ms) |
|-------|------------------|-----------------|--------------|------------|---------------------------|
| Anima-Base-v1.0-Diffusers | 2.36 | 0.00 | 2.12 | 0.23 | 70.94 |
| flux-3-image-klein-base | 6.65 | N/A | N/A | N/A | N/A |
| flux-3-image-klein | 1.11 | N/A | N/A | N/A | N/A |
| Qwen-Image-2512 | 7.38 | 0.02 | 7.34 | 0.01 | 147.62 |
| Qwen-Image-Edit-2511 | 13.81 | N/A | 13.59 | 0.02 | 342.34 |
| Z-Image-Turbo | 0.42 | 0.01 | 0.39 | 0.01 | 50.19 |
| Wan2.2-T2V-A14B-Diffusers | 783.27 | 0.13 | 778.69 | 4.30 | 19469.08 |
| Wan2.2-TI2V-5B-Diffusers | 50.54 | 0.02 | 44.21 | 6.28 | 892.55 |
| LTX-2.3 | 8.96 | 0.40 | 6.77 | 0.56 | 225.54 |
| ideogram-4-fp8 | 3.49 | 0.03 | 3.43 | 0.03 | 174.56 |
| Cosmos3-Super | 119.26 | 0.00 | 116.95 | 1.73 | N/A |
| Wan2.2-I2V-A14B-Diffusers | 766.74 | 0.13 | 754.70 | 4.13 | 18867.06 |
| MiniMax-H3 | 435.96 | 0.04 | 425.55 | 4.79 | 8632.26 |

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


## SGLang Performance Trend (Last 12 Runs)

| Date | Commit | anima_base_t2i_1024 (s) | flux3_base_t2i_1024 (s) | flux3_distilled_t2i_1024 (s) | qwen_image_2512_t2i_1024 (s) | qwen_image_edit_2511 (s) | zimage_turbo_t2i_1024 (s) | wan22_t2v_a14b_720p (s) | wan22_ti2v_5b_720p (s) | ltx2.3_twostage_ti2v_2gpus (s) | ideogram4_fp8_t2i_2gpu (s) | cosmos3_super_t2v_2gpu (s) | wan22_i2v_a14b_720p (s) | minimax_h3_t2va_5s (s) | Trend |
|------|--------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|-------|
| Dec 27 | `72f7dd1` | 2.37 | 6.73 | 1.20 | 7.48 | 13.97 | 0.51 | 783.37 | 50.60 | 9.01 | 3.61 | 119.34 | 766.77 | 435.99 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 25 | `de1b14f` | 2.37 | 6.78 | 1.20 | 7.49 | 13.98 | 0.52 | 783.14 | 50.61 | 9.03 | 3.71 | 119.28 | 766.86 | 428.13 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :arrow_up: |
| Dec 23 | `7a3c46d` | 2.39 | 6.75 | 1.19 | 7.49 | 13.96 | 0.52 | 198.91 | 50.63 | 9.83 | 3.71 | 119.13 | 195.42 | 71.56 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 21 | `ad1c22d` | 2.35 | 6.69 | 1.19 | 7.43 | 13.87 | 0.52 | 198.90 | 50.13 | 9.42 | 3.67 | 117.97 | 195.01 | 71.40 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 19 | `fc969a6` | 2.37 | 6.69 | 1.18 | 7.46 | 13.87 | 0.53 | 201.93 | 50.36 | 10.39 | 3.68 | 118.99 | 198.20 | 72.25 |             |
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
> - wan22_t2v_a14b_720p: SGLang regression +290.9% vs 4-run median (783.37s vs 200.42s)
> - wan22_i2v_a14b_720p: SGLang regression +289.6% vs 4-run median (766.77s vs 196.81s)
> - minimax_h3_t2va_5s: SGLang regression +506.3% vs 4-run median (435.99s vs 71.91s)


---
*Generated by `generate_diffusion_dashboard.py` in SGLang nightly CI.*
