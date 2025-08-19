# Optimized NKI-Llama - 2nd Place Winner, ASPLOS/EuroSys 2025 OPTNKI Competition

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0) 

**This repository contains the source code for our winning entry (2nd Place) in the ASPLOS/EuroSys 2025 Programming Competition.**

Our work significantly enhances the performance of the baseline Llama inference system provided for the competition, originally based on the AWS [nki-llama](https://github.com/aws-samples/nki-llama) codebase.

Contest Website: [https://github.com/asplos-contest/2025/blob/main/OPTNKI.md](https://github.com/asplos-contest/2025/blob/main/OPTNKI.md)

## Overview

The ASPLOS/EuroSys 2025 competition presented a unique challenge: optimizing large language model inference on specialized AI hardware using low-level programming interfaces. Specifically, teams were tasked with implementing the **Llama3.2 1B model** targeting a **single AWS Trainium1 (`trn1`) chip**.

## Our Modifications

We introduced several key changes to the original `nki-llama` codebase including:

*   **GEMM/GEMV Blocking**
*   **Instruction Fusion**
*   **Kernel Fusion**
*  **Implicit Transposition**

## Results

See [Contest Website](https://github.com/asplos-contest/2025/blob/main/OPTNKI.md) for our results


## Getting Started

### Prerequisites

* See requirements.txt for details. `pip install -r requirements.txt`

### Running the Code

```bash
python3 main.py --mode evaluate_all --enable-nki --seq-len 640
```
## Acknowledgments
We thank the competition organizers and AWS for their generous sponsorship of computational resources, which enabled us to perform optimization on the NKI framework.

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](./LICENSE) file for details.

## Cite us

If you find our work useful, please cite us:
```bibtex
@misc{nki-llama-contest,
   author = {{Jierui Xu, Dinghong Song, Dong Li}},
   title = {{Optimized NKI-Llama}},
   year = {2025}
}
```