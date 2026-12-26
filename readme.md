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

Reference-based animation colorization must preserve drawing structure and maintain color consistency across frames. Recent generative methods often require costly iterative inference and can distort fine structural details. We present AnimeMamba, a feed-forward framework for real-time anime video colorization that does not rely on a pretrained generative backbone. Given a 16-frame line art sequence and its first frame in color, AnimeMamba colorizes the remaining 15 frames. To address the uneven distribution of structural cues in line art, we introduce a Line-Adaptive State-Space Block (LA-SSB). Its Line-Adaptive Tokenization (LAT) allocates finer representations to structurally detailed regions through paired token splitting and merging while preserving a fixed token budget. Mamba captures long-range spatiotemporal dependencies with complexity linear in sequence length. Decoupled cross-attention matches sketch features across frames and retrieves color features from the reference and previously decoded frames. On 1,000 test clips, AnimeMamba achieves the highest PSNR and SSIM and the lowest sketch alignment error among the evaluated methods, with LPIPS comparable to LVCD. With 161.6M parameters, less than 6\% of the parameter count of each evaluated diffusion-based baseline, AnimeMamba achieves 88 FPS at $256 \times 256$ resolution on a single NVIDIA RTX 4090 GPU.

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
