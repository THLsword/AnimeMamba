<h1 align="center">
  AnimeMamba:<br>
  <sub>Real-Time and Structure-Preserving Anime Video Colorization</sub>
</h1>

<p align="center">
  HuiGuang Huang, Dong-Yi Wu, Sheng-Yi Yao, JiaWei Ng, Yu Cao, Tong-Yee Lee
</p>


<p align="center">
  <a href="#abstract">Abstract</a> &nbsp;&middot;&nbsp;
  <a href="#results">Results</a> &nbsp;&middot;&nbsp;
  <a href="#environment-setup">Environment Setup</a> &nbsp;&middot;&nbsp;
  <a href="#training">Training</a> &nbsp;&middot;&nbsp;
  <a href="#inference">Inference</a>
</p>

## Abstract

<div align="justify">

Reference-based colorization of anime line art sequences requires structural fidelity and consistent colors across frames. Diffusion models typically involve costly iterative denoising and may distort fine details. To balance fidelity and efficiency, we apply Mamba to this task for the first time. Our lightweight non-generative framework, AnimeMamba, uses linear-time selective scans to model long-range spatiotemporal dependencies without a pretrained video generator. Structural cues are sparse and unevenly distributed, yet uniform grids allocate state updates evenly. Our Line-Adaptive State-Space Block (LA-SSB) redistributes state updates based on local feature responses. Line-Adaptive Tokenization (LAT) pairs splits and merges to preserve sequence length. Multidirectional scans follow the resulting layout. During chunk-wise decoding, decoupled cross-attention matches line art across frames. A learned gate fuses color features retrieved from the first frame and selected earlier predictions. On 1,000 test clips, AnimeMamba achieves the highest PSNR and SSIM and the lowest sketch alignment error among evaluated methods, with LPIPS comparable to LVCD. AnimeMamba has 161.6M parameters, less than 6\% of each diffusion baseline’s parameter count. It achieves real-time throughput of 88.7 FPS at $256 \times 256$ on a single NVIDIA RTX 4090 GPU.

</div>

## Results

Both training and inference use a resolution of $256 \times 256$. Given the first frame as a colored reference, AnimeMamba colorizes the subsequent 15 line art frames.

The examples below are taken from *BanG Dream! It's MyGO!!!!!*, *Chainsmoker Cat*, and *Jaadugar: A Witch in Mongolia*. None of these anime series are included in the training set.

<table>
  <thead>
    <tr>
      <th width="25%" align="center">Reference</th>
      <th width="25%" align="center">Line Art</th>
      <th width="25%" align="center">Ground Truth</th>
      <th width="25%" align="center">Output (Ours)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir32/gif_quick.gif">
          <img src="assets/anime_dir32/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir32): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir116/gif_quick.gif">
          <img src="assets/anime_dir116/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir116): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir41/gif_quick.gif">
          <img src="assets/anime_dir41/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir41): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir195/gif_quick.gif">
          <img src="assets/anime_dir195/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir195): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir233/gif_quick.gif">
          <img src="assets/anime_dir233/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir233): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir246/gif_quick.gif">
          <img src="assets/anime_dir246/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir246): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir300/gif_quick.gif">
          <img src="assets/anime_dir300/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir300): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir315/gif_quick.gif">
          <img src="assets/anime_dir315/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir315): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir333/gif_quick.gif">
          <img src="assets/anime_dir333/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir333): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir581/gif_quick.gif">
          <img src="assets/anime_dir581/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir581): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir604/gif_quick.gif">
          <img src="assets/anime_dir604/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir604): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
    <tr>
      <td colspan="4" align="center">
        <a href="assets/anime_dir655/gif_quick.gif">
          <img src="assets/anime_dir655/gif_quick.gif" width="100%" alt="AnimeMamba colorization comparison (anime_dir655): reference, line art, ground truth, and output, from left to right.">
        </a>
      </td>
    </tr>
  </tbody>
</table>

<p align="right"><a href="#results">Back to results &uarr;</a></p>

## Environment Setup

## Training

## Inference
