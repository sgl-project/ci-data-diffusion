# SGLang-Diffusion Nightly Performance Dashboard

*Generated: Dec 13 | Commit: `ab05fea`*

*Methodology `client-e2e-v1`: client-side latency through each framework's public API, from submit until the output is downloaded; 1 identical client warmup request(s) per case, discarded. First request = the first request after the server reports ready. Server perf dumps are telemetry only.*

*Excluded 25 historical run(s) from baselines and trends because their benchmark ref, measurement methodology or warmup count differs. Missing metadata is not treated as matching explicit metadata.*

> [!WARNING]
> **Performance Regression Detected**
>
> - **wan22_t2v_a14b_720p** (sglang): 783.54s vs 4-run median 199.45s (+292.9%)
> - **ltx2.3_twostage_ti2v_2gpus** (sglang): 10.16s vs 4-run median 9.37s (+8.4%)
> - **wan22_i2v_a14b_720p** (sglang): 767.21s vs 4-run median 193.22s (+297.1%)
> - **minimax_h3_t2va_5s** (sglang): 436.56s vs 4-run median 71.92s (+507.0%)


## SGLang-Diffusion Performance

| Model | Risk | Client samples | Server samples | First request (s) | sglang median (s) |
|-------|------|----------------|----------------|-------------------|---------|
| Anima-Base-v1.0-Diffusers | ✅ | 3 | 3/3 | 2.53 | **2.37** |
| flux-3-image-klein-base | ✅ | 3 | 3/3 | 6.79 | **6.74** |
| flux-3-image-klein | ✅ | 3 | 3/3 | 1.26 | **1.20** |
| Qwen-Image-2512 | ✅ | 3 | 3/3 | 7.48 | **7.47** |
| Qwen-Image-Edit-2511 | ✅ | 3 | 3/3 | 13.94 | **13.96** |
| Z-Image-Turbo | ✅ | 3 | 3/3 | 0.57 | **0.53** |
| Wan2.2-T2V-A14B-Diffusers | ⚠️ | 3 | 3/3 | 764.62 | **783.54** |
| Wan2.2-TI2V-5B-Diffusers | ✅ | 3 | 3/3 | 50.43 | **50.67** |
| LTX-2.3 | ⚠️ | 3 | 3/3 | 16.71 | **10.16** |
| ideogram-4-fp8 | ✅ | 3 | 3/3 | 3.71 | **3.70** |
| Cosmos3-Super | ✅ | 3 | 3/3 | 120.35 | **119.36** |
| Wan2.2-I2V-A14B-Diffusers | ⚠️ | 3 | 3/3 | 748.76 | **767.21** |
| MiniMax-H3 | ⚠️ | 3 | 3/3 | 377.74 | **436.56** |

## SGLang Server-Side Breakdown

| Model | Server total (s) | Text encode (s) | Denoise (s) | Decode (s) | Median denoise step (ms) |
|-------|------------------|-----------------|--------------|------------|---------------------------|
| Anima-Base-v1.0-Diffusers | 2.36 | 0.00 | 2.11 | 0.23 | 70.83 |
| flux-3-image-klein-base | 6.66 | N/A | N/A | N/A | N/A |
| flux-3-image-klein | 1.12 | N/A | N/A | N/A | N/A |
| Qwen-Image-2512 | 7.37 | 0.02 | 7.33 | 0.01 | 147.35 |
| Qwen-Image-Edit-2511 | 13.81 | N/A | 13.60 | 0.02 | 342.37 |
| Z-Image-Turbo | 0.43 | 0.01 | 0.41 | 0.01 | 51.38 |
| Wan2.2-T2V-A14B-Diffusers | 783.48 | 0.13 | 778.84 | 4.33 | 19472.13 |
| Wan2.2-TI2V-5B-Diffusers | 50.60 | 0.02 | 44.28 | 6.27 | 894.01 |
| LTX-2.3 | 10.05 | 0.40 | 7.83 | 0.57 | 260.24 |
| ideogram-4-fp8 | 3.58 | 0.13 | 3.42 | 0.03 | 174.48 |
| Cosmos3-Super | 119.26 | 0.00 | 116.85 | 1.74 | N/A |
| Wan2.2-I2V-A14B-Diffusers | 767.12 | 0.13 | 754.74 | 4.37 | 18867.27 |
| MiniMax-H3 | 436.53 | 0.05 | 425.91 | 5.07 | 8658.37 |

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


## SGLang Performance Trend (Last 5 Runs)

| Date | Commit | anima_base_t2i_1024 (s) | flux3_base_t2i_1024 (s) | flux3_distilled_t2i_1024 (s) | qwen_image_2512_t2i_1024 (s) | qwen_image_edit_2511 (s) | zimage_turbo_t2i_1024 (s) | wan22_t2v_a14b_720p (s) | wan22_ti2v_5b_720p (s) | ltx2.3_twostage_ti2v_2gpus (s) | ideogram4_fp8_t2i_2gpu (s) | cosmos3_super_t2v_2gpu (s) | wan22_i2v_a14b_720p (s) | minimax_h3_t2va_5s (s) | Trend |
|------|--------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|-------|
| Dec 13 | `ab05fea` | 2.37 | 6.74 | 1.20 | 7.47 | 13.96 | 0.53 | 783.54 | 50.67 | 10.16 | 3.70 | 119.36 | 767.21 | 436.56 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :arrow_up: |
| Dec 11 | `a9e4548` | 2.38 | 6.75 | 1.19 | 7.49 | 13.96 | 0.52 | 198.91 | 50.62 | 9.60 | 3.70 | 118.97 | 195.11 | 71.68 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_up:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 09 | `f0707d2` | 2.36 | 6.77 | 1.19 | 7.50 | 13.94 | 0.52 | 199.76 | 50.62 | 9.02 | 3.74 | 118.31 | 193.25 | 71.96 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :arrow_down:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 07 | `bdb329b` | 2.35 | 6.79 | 1.20 | 7.65 | 13.92 | 0.53 | 199.25 | 50.64 | 9.32 | 3.73 | 118.01 | 193.19 | 71.89 | :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow:  :left_right_arrow: |
| Dec 05 | `4d2b0ae` | 2.35 | 6.77 | 1.20 | 7.67 | 13.93 | 0.53 | 199.64 | 50.63 | 9.43 | 3.74 | 118.27 | 193.09 | 71.98 | -- |

> [!CAUTION]
> **Action Required — Performance Alert**
>
> The following cases need attention:
> - wan22_t2v_a14b_720p: SGLang regression +292.9% vs 4-run median (783.54s vs 199.45s)
> - ltx2.3_twostage_ti2v_2gpus: SGLang regression +8.4% vs 4-run median (10.16s vs 9.37s)
> - wan22_i2v_a14b_720p: SGLang regression +297.1% vs 4-run median (767.21s vs 193.22s)
> - minimax_h3_t2va_5s: SGLang regression +507.0% vs 4-run median (436.56s vs 71.92s)


---
*Generated by `generate_diffusion_dashboard.py` in SGLang nightly CI.*
