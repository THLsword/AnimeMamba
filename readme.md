<h1 align="center">
  AnimeMamba:<br>
  <sub>Real-Time and Structure-Preserving Anime Video Colorization</sub>
</h1>

<p align="center">
  HuiGuang Huang, Dong-Yi Wu, Yu Cao, Tong-Yee Lee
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

Reference-based line art animation colorization requires accurate color propagation while preserving drawing structure and maintaining temporal consistency. Recent approaches based on large pretrained generative models produce compelling results, but often require costly iterative inference and can alter structural details. We present AnimeMamba, a feed-forward framework trained from scratch that processes fixed-length sequences consisting of one colored reference frame followed by 15 line art frames, predicting colors for the latter. To account for the sparse and uneven distribution of structural information in line drawings, we introduce a Line-Adaptive State-Space Block (LA-SSB). Its Line-Adaptive Tokenization (LAT) redistributes a fixed token budget through splitting and merging, allocating finer representations to structurally detailed regions without increasing sequence length. Mamba-based selective state-space modeling captures long-range spatial and temporal dependencies with complexity linear in sequence length. For color transfer, decoupled cross-attention establishes correspondences using sketch features and retrieves the associated color features from the reference frame and previously decoded frames. On the evaluated benchmark, AnimeMamba achieves the highest PSNR and SSIM and the lowest sketch alignment error among the compared methods, with a similar LPIPS score to LVCD. The model contains 161.6M parameters and achieves an inference throughput of 88 FPS when colorizing 15-frame clips at $256 \times 256$ on a single NVIDIA RTX 4090 GPU.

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
