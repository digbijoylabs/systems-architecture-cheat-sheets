# 02 · Sovereign Compute Chokepoints

**Companion Monograph:** *The Sovereign Illusion* by Victor Brooks  
- Book Overview: https://digbijoylabs.com/books/the-sovereign-illusion/  
- Amazon Edition (`B0HMS4JJ1R`): https://www.amazon.com/dp/B0HMS4JJ1R  
- Companion Repo: https://github.com/digbijoylabs/the-sovereign-illusion  
- Interactive Workbench: https://digbijoylabs.github.io/systems-architecture-cheat-sheets/

---

## Global AI Supply-Chain Chokepoints

1. **Lithography (EUV & High-NA EUV)**
   - Sub-5nm logic depends on ASML EUV scanners, Zeiss optics, and Cymer laser light sources.
   - DUV multi-patterning workarounds impose steep yield, mask-count, and wafer-cost penalties.

2. **Advanced Packaging (CoWoS / 2.5D Interposers)**
   - Silicon interposer capacity gates total AI accelerator ship volume independently of wafer fab starts.
   - CoWoS substrate bottlenecks propagate directly into 6–12 month cluster delivery delays.

3. **High-Bandwidth Memory (HBM3E / HBM4)**
   - Memory-wall bound LLM inference and training scale with stacked DRAM dies, TSV yield, and base-die logic.
   - HBM qualification and packaging are concentrated across SK hynix, Samsung, and Micron.

4. **EDA, IP Cores & Interconnect Fabrics**
   - Leading-edge tapeouts rely on tightly coupled EDA toolchains, SerDes PHY IP, and NVLink/UALink scale-up fabrics.
   - True compute sovereignty requires end-to-end resilience across lithography, memory, packaging, and firmware.
