# Tire Wear Lab

A browser-based tire wear simulator. One tire runs on a rolling road while a brush model computes contact, friction, temperature and wear at every step. The app shows tread depth per rib, mass lost and an estimate of tire wear particles (TWP / PM10 / PM2.5) as the run goes.

Everything is in a single file, `index.html`. three.js is loaded from jsDelivr, so the first load needs a network connection.

## Run it

**Live:** https://cguldogan.github.io/tire-wear-lab/

To run it locally, open `index.html` in a modern browser. Or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## What you can change

- Speed, slip ratio, slip angle, camber, vertical load, inflation pressure and ambient temperature
- Road surface and tread compound
- Presets: mixed passenger, highway, urban stop-go, alignment study, lock-up flat spot, and the LAT100 lab wheel from [LIC]
- Wear law (Reye, Archard, Braghin/Radrizzani, Liu–Cebon, Shepherd), friction model, rigid or flexible carcass
- Time warp, plus a distance multiplier `M` for fast-forwarding wear

The **Experiments** tab runs built-in sweeps, such as surfaces and wear laws. **Run to TWI** keeps the simulation going until the tread reaches the 1.6 mm wear indicator. **Export JSON / CSV** saves the run.

## Model in brief

- **Contact and forces:** a brush model on the tread ribs with a quartic contact-pressure distribution (STO).
- **Friction:** choose between two modes. The default uses Grosch-type adhesion and hysteresis bells with a WLF temperature shift; its constants are assumed. The other is the Savkoor/Stribeck form from STO (eq. 19), which has no temperature dependence. Road surfaces are scaled by their texture parameters (FAR), and the compound table comes from LIC.
- **Wear:** friction-power-density laws with a run-in phase (REV). An optional rule weights wear by the adhesive share of friction (HAT).
- **Thermal:** surface and bulk temperatures, coupled back into friction.
- **Particles:** emissions are bookkeeping on the simulated mass loss, using an assumed size distribution (LIC). This is not a measurement model.

Every parameter in the **Model card** tab is tagged by origin: **T** for a value from a paper table, **F** for a law form from a paper with assumed constants, and **A** for an assumption.

## Limitations

- One tire on a rolling road, with a quasi-steady brush model evaluated every step.
- Absolute wear is calibrated to an assumed 6.4 mm per 50,000 km on the mixed cycle. Treat the numbers as trends and comparisons, not predictions for a specific tire.
- Track surfaces are rank-only.
- The adhesive-share wear rule extends a binary experimental finding (HAT) into a proportional assumption.
- Particle and PM output is an estimate derived from the simulated mass loss.

## References

The bracketed keys match the source tags used in the app and its Model card.

- **[STO]** D. Stocco, F. Biral, E. Bertolazzi (2024). A physical tire model for real-time simulations. *Mathematics and Computers in Simulation* 223, 654–676. https://doi.org/10.1016/j.matcom.2024.04.020
- **[REV]** R. Maglione et al. (2026). A comprehensive review on rubber wear modeling with focus on tire applications. *iScience* 29(2), 114755. https://doi.org/10.1016/j.isci.2026.114755
- **[FAR]** F. Farroni et al. (2025). Impact of the tire/road local contact area on tire friction, with a novel approach based on Greenwood–Williamson theory and validation in both laboratory and outdoor racing environments. *Tribology International* 210, 110772. https://doi.org/10.1016/j.triboint.2025.110772
- **[HAT]** S. Hatanaka et al. (2025). Correlation between friction and wear of rubber: An experimental approach based on the disconnections of Stribeck curves. *Wear* 562–563, 205623. https://doi.org/10.1016/j.wear.2024.205623
- **[LIC]** J. Licher et al. (2023). Experimental investigation of the tire wear process using camera-assisted observation assessed by numerical modeling. *Tribology International* 189, 108918. https://doi.org/10.1016/j.triboint.2023.108918
- **[PLA]** E. H. Plaschka et al. (2025). Developing a more representative friction and wear simulator for tire tread compounds. *Polymer Testing* 143, 108688. https://doi.org/10.1016/j.polymertesting.2025.108688

Other models mentioned in the app (Ivanov, Braghin/Radrizzani, Grosch, Huang and others) are cited as they are summarised in the review [REV], not from their original papers.

## License

MIT. See [LICENSE](LICENSE).
