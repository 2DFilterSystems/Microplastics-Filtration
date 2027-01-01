# Microplastics-Filtration
An open-hardware initiative dedicated to advancing microplastic filtration through applied science, collaborative engineering, and global adoption.
Our mission
This project is for the people. By making our microplastic filtration technology accessible, we hope to encourage its widespread adoption, improvement, and integration into everyday plastic-packaged consumables around the world.

We invite individuals, researchers, engineers, and manufacturers to use the CAD files, build upon the technology, and develop new applications for it.
The technology
The 2D Bottle Filter is a modular filtration system designed for finished packaged beverages. It attaches to an existing compatible bottle, allowing filtration at the point of consumption without requiring specialized drinkware.

The original design is based on the PCO-1881 bottle neck finish. Its reusable hardware, replaceable filtration media, and interchangeable components provide a foundation for other bottle designs, straws, reusable drinkware, and future products. This specific neck design is compatible with the majority of drinks on the market.

Our objective is to address a specific contaminant rather than introduce unnecessary filtration technologies. Because the system is intended for beverages already suitable for consumption, activated carbon and other technologies targeting dissolved chemicals, chlorine, taste, or odor are not part of this mechanical particle-filtration design. NSF/ANSI 42 and 401 address broader filtration claims, but bottled-water quality requirements do not guarantee the absence of other contaminants. The Bottle Filter is not intended to purify unsafe water but rather to filter microplastics out of packaged finished beverages of an PCO-1881 neck finish. 
Materials and assembly
Component	Description
CAD files	Bottle Filter housing components, including the coupling and joiner.
Polypropylene glazed felt (PGF)	Replaceable filtration medium with a nominal 1 µm rating.
Silicone gasket(s)	Sealing elements that help prevent leakage and bypass around the filter.
Polypropylene glazed felt (PGF) is a fibrous filtration material used in liquid and industrial particulate filtration. Here, it is applied as a physical barrier to suspended particles in finished beverages.

PGF can be purchased as filter fabric, sheets, or filter bags from filtration suppliers and online marketplaces such as Amazon. Silicone gaskets can also be purchased through these suppliers.
1. Download the STEP files and 3D-print the housing components.
2. Obtain nominal 1 µm-rated PGF and silicone gaskets that fit the design.
3. Cut the PGF into a circular disc matching the filter seat.
4. Insert the disc and gasket(s) into their respective seats and assemble the filter.
5. Check fit, sealing, and flow before conducting filtration experiments.
Additive manufacturing allows individuals to fabricate and modify the hardware locally. The filtration medium can be replaced independently of the housing.

Material safety: Not all industrial PGF, silicone gaskets, or printing materials are suitable for food contact. Verify suitability of all wetted materials and the finished assembly under the intended conditions. Unqualified prototypes should be used for research testing, not drinking-water consumption.
Reference: The Bottle Filter is intended to be printed with Durable Biomed Resin from a Formlabs printer. The PGF is already used for water filteration in reverse osmoses systems. Silicone gaskets are already adopted for medical and consumer products. None of these components suggest added pollution towards any filtered sample. 
Mathematical proof of concept
Qian et al. (2024) identified approximately 240,000 plastic particles per liter on average in samples from three bottled-water brands, with approximately 90% classified as nanoplastics.

Our Python/NumPy model demonstrates why capturing larger particles can remove a substantial proportion of plastic mass even when most particles by count are nanoscale.

For spherical particles of equal density, mass is proportional to the cube of the particle diameter:

m = ρπd³/6

A 2 µm particle has 1,000 times the mass of a 0.2 µm particle at the same density. Using an illustrative population of 240,000 particles/L (24,000 at 2.0 µm, 21,600 at 0.6 µm, and 194,400 at 0.2 µm), the model assumes complete capture at or above each ideal cutoff.
Ideal filtration cutoff	Particle count removed	Plastic mass removed
1.0 µm	10.00%	96.86%
0.5 µm	19.00%	99.22%
This illustrates the rationale for the 1 µm filtration design and opportunities to explore finer media.

These are theoretical estimates, not measured or independently verified filtration efficiencies. The representative particle sizes and size distribution are model assumptions. A nominal rating does not guarantee an absolute cutoff, nanoplastic removal, or a reduction in health risk. Actual performance requires independent testing of removal by count and mass, leakage, shedding, flow, and service life.
Community development
We want this technology to be used, improved, and expanded by the community.
- Adapt the CAD files to additional bottles, containers, and packaged consumables.
- Explore alternative filtration media, improved seals, and manufacturing methods.
- Validate performance and share your findings.
- Develop new applications and contribute improvements through GitHub.
The platform is built around reusable hardware, replaceable filtration media, and silicone sealing elements. Our goal is to make this technology more accessible and encourage its integration into products worldwide.
License
CERN-OHL-W-2.0	Anyone can use and commercialize the technology, but must share covered modifications when distributed.
References
- Mason et al. (2018). Synthetic Polymer Contamination in Bottled Water. Frontiers in Chemistry.
- Qian et al. (2024). Rapid single-particle chemical imaging of nanoplastics by SRS microscopy. PNAS.
- NSF — Standards for Water Treatment Systems
- FDA — Bottled Water Safety
## Mathematical Model and Technical Documentation

The mathematical derivation and Python-based computational model provide the theoretical foundation for estimating microplastic filtration efficiency.

[View the Mathematical Proof and Computational Model](https://2dfiltersystems.github.io/Microplastics-Filtration/MPCalcProof.html)
