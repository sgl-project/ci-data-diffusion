# SGLang-Diffusion Nightly Performance Dashboard

*Generated: Jan 01 | Commit: `fdcc10c`*

*Methodology `client-e2e-v1`: client-side latency through each framework's public API, from submit until the output is downloaded; 1 identical client warmup request(s) per case, discarded. First request = the first request after the server reports ready. Server perf dumps are telemetry only.*

*Excluded 15 historical run(s) from baselines and trends because their benchmark ref, measurement methodology or warmup count differs. Missing metadata is not treated as matching explicit metadata.*

## SGLang-Diffusion Performance

| Model | Risk | Client samples | Server samples | First request (s) | sglang median (s) |
|-------|------|----------------|----------------|-------------------|---------|
| Anima-Base-v1.0-Diffusers | ✅ | 3 | 3/3 | 2.67 | **2.35** |
| flux-3-image-klein-base | ✅ | 3 | 3/3 | 6.77 | **6.70** |
| flux-3-image-klein | ✅ | 3 | 3/3 | 1.27 | **1.19** |
| Qwen-Image-2512 | ✅ | 3 | 3/3 | 7.56 | **7.45** |
| Qwen-Image-Edit-2511 | ✅ | 3 | 3/3 | 13.92 | **13.86** |
| Z-Image-Turbo | ✅ | 3 | 3/3 | 0.66 | **0.50** |
| Wan2.2-T2V-A14B-Diffusers | ✅ | 3 | 3/3 | 199.64 | **198.80** |
| Wan2.2-TI2V-5B-Diffusers | ✅ | 3 | 3/3 | 49.19 | **49.19** |
| LTX-2.3 | ✅ | 3 | 3/3 | 9.73 | **8.51** |
| ideogram-4-fp8 | ✅ | 3 | 3/3 | 3.70 | **3.58** |
| Cosmos3-Super | ✅ | 3 | 3/3 | 118.58 | **117.75** |
| Wan2.2-I2V-A14B-Diffusers | ✅ | 3 | 3/3 | 195.37 | **195.32** |
| MiniMax-H3 | ✅ | 3 | 3/3 | 71.16 | **71.47** |

## SGLang Server-Side Breakdown

| Model | Server total (s) | Text encode (s) | Denoise (s) | Decode (s) | Median denoise step (ms) |
|-------|------------------|-----------------|--------------|------------|---------------------------|
| Anima-Base-v1.0-Diffusers | 2.34 | 0.00 | 2.10 | 0.23 | 70.42 |
| flux-3-image-klein-base | 6.62 | N/A | N/A | N/A | N/A |
| flux-3-image-klein | 1.11 | N/A | N/A | N/A | N/A |
| Qwen-Image-2512 | 7.35 | 0.02 | 7.31 | 0.01 | 146.98 |
| Qwen-Image-Edit-2511 | 13.71 | N/A | 13.49 | 0.02 | 340.40 |
| Z-Image-Turbo | 0.41 | 0.01 | 0.39 | 0.02 | 49.46 |
| Wan2.2-T2V-A14B-Diffusers | 198.76 | 0.14 | 196.91 | 1.48 | 4922.61 |
| Wan2.2-TI2V-5B-Diffusers | 49.11 | 0.02 | 43.77 | 5.28 | 884.13 |
| LTX-2.3 | 8.43 | 0.40 | 6.27 | 0.56 | 207.46 |
| ideogram-4-fp8 | 3.46 | 0.03 | 3.40 | 0.03 | 172.79 |
| Cosmos3-Super | 117.71 | 0.00 | 115.63 | 1.51 | N/A |
| Wan2.2-I2V-A14B-Diffusers | 195.26 | 0.13 | 191.46 | 1.42 | 4783.56 |
| MiniMax-H3 | 71.41 | 0.04 | 69.16 | 1.24 | 1400.40 |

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


## SGLang Performance Trend (Last 15 Runs)

| Date | Commit | anima_base_t2i_1024 (s) | flux3_base_t2i_1024 (s) | flux3_distilled_t2i_1024 (s) | qwen_image_2512_t2i_1024 (s) | qwen_image_edit_2511 (s) | zimage_turbo_t2i_1024 (s) | wan22_t2v_a14b_720p (s) | wan22_ti2v_5b_720p (s) | ltx2.3_twostage_ti2v_2gpus (s) | ideogram4_fp8_t2i_2gpu (s) | cosmos3_super_t2v_2gpu (s) | wan22_i2v_a14b_720p (s) | minimax_h3_t2va_5s (s) | Trend |
|------|--------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|-------|
| Jan 01 | `fdcc10c` | 2.35 | 6.70 | 1.19 | 7.45 | 13.86 | 0.50 | 198.80 | 49.19 | 8.51 | 3.58 | 117.75 | 195.32 | 71.47 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :arrow_down: |
| Dec 31 | `cdd0349` | 2.37 | 6.74 | 1.20 | 7.49 | 13.95 | 0.51 | 783.57 | 49.64 | 9.13 | 3.61 | 119.01 | 766.91 | 436.12 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:     :left_right_arrow:    |
| Dec 29 | `a856b04` | 2.38 | 6.75 | 1.20 | 7.47 | 13.96 | 0.51 | N/A | N/A | N/A | 3.60 | N/A | N/A | N/A | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:     :left_right_arrow:    |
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

---
*Generated by `generate_diffusion_dashboard.py` in SGLang nightly CI.*
