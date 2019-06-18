# Atomic/Bem

Kaizen follows [BEM concepts](https://en.bem.info/methodology/key-concepts/). Everything should be BEM blocks. Organised in atomic hierarchy for cleaner structure of blocks tree.

So basically you need to add:

1. Atom for minimal smallest functional units.
2. Molecule for atoms combinations.
3. Organizm for complex structures.

Also you can define `helper` for common used styles like global positioning, or background gradients or something which is not in elements list and `template` for page templates. Not recommended to add lot of basic styles because according to BEM block should be independent from its environment.

## Further reading

- https://css-tricks.com/abem-useful-adaptation-bem/
- https://www.lullabot.com/articles/bem-atomic-design-a-css-architecture-worth-loving
- http://atomicdesign.bradfrost.com/chapter-2/
