# Preserving Bengali Historical Print: Newspaper Layout Analysis and OCR

**Umbrella Superset Repository** combining both internship components (**`IndicDLP-Ad-Classifier`** and **`IndicDLP-100Page-Annotation-OCR`**) as Git submodules without altering either upstream repository or their embedded links.

- **Author:** Abhinav Dey - Intern (`Intern ID: IDEAS TIH/INTERN/2026/2323`)
- **Supervision:** Dr. Sujoy Kumar Biswas, Mr. Ritam Ghosh
- **Host:** IDEAS-TIH, Indian Statistical Institute, Kolkata

---

## Live Interactive Websites

- **Interactive 15-Slide Web Presentation & `.pptx` Download:**  
  [https://editing-karne-wala.github.io/IndicDLP-Ad-Classifier/](https://editing-karne-wala.github.io/IndicDLP-Ad-Classifier/)
- **Full Technical Report, LaTeX (`main.tex`) & Overleaf `.zip`:**  
  [https://editing-karne-wala.github.io/IndicDLP-Ad-Classifier/report/](https://editing-karne-wala.github.io/IndicDLP-Ad-Classifier/report/)

---

## Included Component Repositories (Git Submodules)

| Submodule Directory | Component Role | Upstream Repository | Scope & Verified Outcomes |
| :--- | :--- | :--- | :--- |
| [`IndicDLP-Ad-Classifier/`](https://github.com/Editing-Karne-Wala/IndicDLP-Ad-Classifier) | **Major** | [`Editing-Karne-Wala/IndicDLP-Ad-Classifier`](https://github.com/Editing-Karne-Wala/IndicDLP-Ad-Classifier) | `Hardened_Ad_Dataset` (`68,043` crops across `80/10/10` train/evaluation/test splits), `224x224` letterbox padding, `ResNet-18` (`85.01%` test accuracy, `0.9334` ROC-AUC, `-27.1%` editorial false positives vs. `Modified LeNet-5`), structural broadsheet gating across `30` unseen scans (`367` ads isolated, `2,247` news protected in `~4.85 s/page`). |
| [`IndicDLP-100Page-Annotation-OCR/`](https://github.com/Editing-Karne-Wala/IndicDLP-100Page-Annotation-OCR) | **Minor** | [`Editing-Karne-Wala/IndicDLP-100Page-Annotation-OCR`](https://github.com/Editing-Karne-Wala/IndicDLP-100Page-Annotation-OCR) | `100`-page January 1946 Label Studio pruning (`8,258` raw detections, `-2,508` ads removed, `5,750` clean boxes across 5 editorial classes) and hybrid Gemini Flash + EasyOCR Bangla pipeline (`5,707 / 5,750` = `99.25%` transcriptions). |

---

## Cloning Both Repositories Together

```bash
git clone --recurse-submodules https://github.com/Editing-Karne-Wala/IndicDLP-Ad-Classifier-and-100Page-Annotation-OCR.git
```

All paths, file references, and GitHub Pages websites inside [`IndicDLP-Ad-Classifier`](https://github.com/Editing-Karne-Wala/IndicDLP-Ad-Classifier) and [`IndicDLP-100Page-Annotation-OCR`](https://github.com/Editing-Karne-Wala/IndicDLP-100Page-Annotation-OCR) remain completely unchanged at their original URLs.
