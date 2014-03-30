# Computing boolean network attractors for target identification

Arnaud Poret arnaud.poret@gmail.com

## Abstract

### Background

Target identification aims at identifying, in pathologically disturbed biological systems, biomolecules whose function should be therapeutically modified in order to alleviate, or ultimately cure, the physiological consequences of the corresponding pathology. In an attempt to improve the efforts made in this area thanks to _in silico_ tools, an algorithm based on the computation of boolean network attractors is proposed. It assumes that the attractors of a dynamical system, such as a boolean network, correspond to the phenotypes produced by the modeled biological network. Under this assumption, the algorithm identifies target combinations together with the therapeutic modifications to be applied to them, here called bullets, which allow pathologically disturbed biological networks to avoid attractors responsible for pathological phenotypes.

### Result

The algorithm was tested on a published boolean model of the mammalian cell cycle where the retinoblastoma protein was constituvely inactivated as seen in diseases such as cancer. It returned four effective bullets able to remove the attractors responsible for pathological phenotypes, that is the attractors not reached by the non-pathologically disturbed biological network.

### Conclusion

Under the assumption linking dynamical system attractors and biological network phenotypes, the results showed that the algorithm succeeds in performing the proposed _in silico_ target identification. However, as with any _in silico_ evidence, it should be considered as such: there is a bridge to cross between theory and practice. Nevertheless, it is expected that the algorithm will take its place in, and contribute to, work done in target identification.
