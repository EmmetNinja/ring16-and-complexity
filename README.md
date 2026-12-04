# Exact depth-one AND complexity for 16-bit cyclic quadratic maps

The minimum is **14 AND gates at multiplicative depth one** for the sixteen four-distance sets listed in the [preprint](paper.pdf). Two representative circuits use 122 and 135 XOR gates, respectively; the XOR counts are not claimed optimal. The lower bound does not cover circuits of unrestricted AND depth.

- [Preprint](paper.pdf) and [LaTeX source](paper.tex)
- [Verification package](verification.zip): the two circuits, finite exclusion witnesses, and standalone replay code

To reproduce (Python 3, pip, and a C++17 g++ compiler), extract the archive and run from its root:

    python3 -m pip install z3-solver==4.15.4.0
    sh ring16/replay_minimum.sh
    python3 verify_extension.py

The replay should report a one-layer minimum of 14 AND for each representative, covering 12,288 and 9,216 second-plane branches respectively. The extension checker verifies the transfer to the other distance sets. The general-purpose search engine is not included.
