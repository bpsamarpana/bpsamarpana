# Boggu Priestly Samarpana

VLSI Design Engineer at AMD (Multimedia / Video IP). I work on faster, energy-efficient hardware for AI at the edge, with autonomous vehicles and medical imaging as target applications.

**Research question:** why does making one part of a chip faster not always make the whole system faster?

[Google Scholar](https://scholar.google.com/citations?user=T3t0s98AAAAJ)

---

## Research interests

- Approximate computing for deep learning inference
- Hardware accelerators on FPGAs and in silicon
- Memory-aware and in-memory computing architectures
- Hardware/software co-design for edge AI

## Projects

| Project | What it is | Status |
|---|---|---|
| [Approximate multipliers for CNN inference](https://github.com/bpsamarpana/approx-multipliers-cnn) | Two approximate multipliers with a CUDA framework for testing them inside CNNs; about 6x better power-delay product. Published at VLSID 2026. | Paper published, code coming soon |
| [ACDM-CSA: bias-corrected approximate multiplier on FPGA](https://github.com/bpsamarpana/acdm-csa) | A follow-up multiplier that corrects its own bias inside the circuit, tested in Sobel and 3-D MRI filter IPs on a ZCU104 FPGA board. | Manuscript in preparation, code coming soon |
| [Undergraduate projects](https://github.com/bpsamarpana/undergraduate-projects) | IoT health monitor, contactless sanitizer dispenser, Peltier mini-fridge. | Description only |

## Publication

- **B. P. Samarpana**, Siddharth R. K., Geeta Shet, Nithin Kumar Y. B., Vasantha M. H., "Partial Product Grouping-Based Approximate Multipliers for Deep Learning Inference," *39th International Conference on VLSI Design (VLSID 2026)*, pp. 323 to 328. [DOI: 10.1109/VLSID68508.2026.00069](https://doi.org/10.1109/VLSID68508.2026.00069) (Oral presentation)

## Experience

- **AMD**, VLSI Design Engineer, Multimedia / Video IP, Hyderabad (Dec 2025 to present)
  - Develop video and image-processing IPs in Vitis HLS and integrate them in Vivado for Versal FPGAs.
  - Helped a video pipeline on a Versal VEK385 meet timing at 600 MHz, twice its default frequency, by optimizing its slowest IPs.
  - Designed a single 3D-LUT and colour-space-conversion IP for SDR-to-HDR images.
- **Intel**, SoC Design Intern, Physical Design (Floorplan), Bangalore (Jul 2024 to Jun 2025)
  - Built die floorplans for flip-chip SoCs, placed IO pins and loaded bump patterns with Tcl scripts.
  - Converted GDS to die format in Synopsys IC Compiler II.

## Education

- **M.Tech, VLSI**, National Institute of Technology Goa (2023 to 2025). Second rank. Thesis: "Efficient Approximate Carry Disregard Multiplier in Edge AI," advised by Dr. Vasantha M. H. and Dr. Nithin Kumar Y. B.
- **B.Tech, Electronics and Communication Engineering**, Sri Krishnadevaraya University College of Engineering and Technology (2017 to 2021). Second rank.

## Tools

Verilog · Vitis HLS · Vivado · Vitis IDE · Synopsys IC Compiler II · Cadence · CUDA · Python · ONNX · Tcl · ZCU104 · ZCU106 · VEK385 · PYNQ-Z2
