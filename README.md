# Architect-Ant: Editable Automatic Furnishing of Architectural Floor Plans

Project page: **https://olddelorean.github.io/Architect-Ant/**

Fedor Rodionov, Aleksandar Cvejić, Michael Birsak, John Femiani, Peter Wonka

[Paper (arXiv)](https://arxiv.org/pdf/2606.10953) · [AntPlan dataset](https://huggingface.co/datasets/OldDelorean/AntPlan)

The [room gallery](https://olddelorean.github.io/Architect-Ant/#explore) shows 24 floor plans with the revised baseline runs and the original Architect-Ant demos. The separate [blind comparison](https://olddelorean.github.io/Architect-Ant/#preference) reports aggregate results for the final text-only models against SceneSmith on all 109 rooms in Table 3a.

The [home gallery](https://olddelorean.github.io/Architect-Ant/#houses) compares 17 selected Architect-Ant homes with Holodeck on the same plans and SceneSmith on different plans. Switch between the judged images and interactive 3D views, or open each pair’s judge explanations.

The static site has no build step; three.js loads from a CDN.

## Preview locally

The page fetches `.glb` and `.json` files, so serve it over HTTP (opening `index.html` from disk will not work):

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Citation

```bibtex
@inproceedings{rodionov2027architectant,
  title     = {Architect-Ant: Editable Automatic Furnishing of Architectural Floor Plans},
  author    = {Rodionov, Fedor and Cveji{\'c}, Aleksandar and Birsak, Michael and
               Femiani, John and Wonka, Peter},
  booktitle = {Proceedings of the International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
```
