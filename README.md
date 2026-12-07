# Dysarthria Differential Assessment

A mobile-responsive, browser-based clinician checklist to document motor-speech findings and compare descriptive profiles across seven dysarthria subtypes:

- Flaccid
- Spastic
- Unilateral upper motor neuron (UUMN)
- Ataxic
- Hypokinetic
- Hyperkinetic
- Mixed (clinician-selected; may combine any two or more components)

## Use

Open `index.html` in a modern browser, or enable GitHub Pages for this repository and select the branch/root folder containing the file.

The tool records:
- Patient and relevant case-history information
- Neuromotor/oral mechanism observations
- Voice, breathing, resonance, articulation, and prosody features
- Speech tasks completed
- Hyperkinetic movement phenomenology
- Clinician impression and final differential selection

Each finding is recorded as Present, Absent, or Not assessed. Missing / unassessed findings are excluded from descriptive profile concordance counts and are never treated as absent. General shared findings are not used to differentiate subtype profiles.

## Important clinical limitation

This is an original, literature-informed prototype and **not a validated diagnostic instrument**. The displayed profile concordance is a transparent descriptive count of mapped features present among mapped features assessed. It is not a probability, diagnostic score, or validated cutoff. The tool does not independently diagnose dysarthria, identify lesion location, or infer etiology. Final interpretation requires a qualified clinician, case history, neurological examination, and additional assessment as indicated. Content validity, inter-/intra-rater reliability, scoring, and clinical utility should be studied before research or routine diagnostic use.

The checklist is not a reproduction of a proprietary standardized test.

## Sources informing the checklist

1. Duffy, J. R. *Motor Speech Disorders: Diagnosis and Treatment*, 3rd ed. Chapters 3–10 (motor speech evaluation and dysarthria subtypes; including UUMN and mixed dysarthria).
2. Darley, F. L., Aronson, A. E., & Brown, J. R. (1969). Differential diagnostic patterns of dysarthria. *Journal of Speech and Hearing Research*, 12, 246–269.
3. Nilsson, P., et al. (2015). Perceptual assessment of dysarthria: Comparison of a general and a detailed assessment protocol. *Logopedics Phoniatrics Vocology*. Supplementary material, Appendix 1.

## Privacy

The prototype runs locally in the browser. It does not transmit assessment data to a server and does not automatically persist patient data. JSON export and printing are user-initiated. Apply local institutional privacy and data-governance requirements before entering identifiable information.
