# Architect-Ant: Editable Automatic Furnishing of Architectural Floor Plans

Project page: **https://olddelorean.github.io/Architect-Ant/**

Fedor Rodionov, Aleksandar Cvejić, Michael Birsak, John Femiani, Peter Wonka

[Paper (arXiv)](https://arxiv.org/pdf/2606.10953) · [AntPlan dataset](https://huggingface.co/datasets/OldDelorean/AntPlan)

The [room gallery](https://olddelorean.github.io/Architect-Ant/#explore) shows 24 shells with the revised baseline runs and the original Architect-Ant demos. In the [blind room study](https://olddelorean.github.io/Architect-Ant/#preference), browse all 109 image pairs from the paper and reveal the methods and judges’ decisions. [Download the 218 votes, explanations, scores and image hashes](assets/data/room-votes.csv). This study used the original image-conditioned model, not the interactive demos.

The [house gallery](https://olddelorean.github.io/Architect-Ant/#houses) shows 17 curated Architect-Ant homes against Holodeck on the same plans and SceneSmith on different plans. Switch between each pair’s judged images and interactive 3D views. [Download the votes and zone ratings](assets/data/house-votes.csv) or inspect the [pair assignments, image hashes and explanations](assets/data/houses.json).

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
