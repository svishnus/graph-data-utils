# Parallel Graph Format Conversion

- PBBS uses .adj files
- Gunrock and cuGraph use .csr and .mtx files
- Rough idea - copy over existing utils and parallelize them using MPL / Parlay / Rayon maybe? Even cuda perhaps?
- Reach goal - hybridize this too 🙂
